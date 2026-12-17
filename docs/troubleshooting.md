# Lab troubleshooting

Use this reference only if a lab command fails. Match the error below before running recovery commands. Run commands in PowerShell from the project directory containing `azure.yaml`, and replace placeholders with values from your lab environment or the error message.

In a hosted lab, follow your provider's support and cleanup policies. Only update installed tools, create identities, or purge resources if your lab account is authorized to do so. Otherwise, ask your provider for assistance.

## Optional starter-template extension errors

**Symptom**: `azd init` for the optional starter template fails while installing `azure.ai.agents`, with an error such as `dependency azure.ai.inspector not found`.

**Resolution**: The external template can declare extensions that the core Bicep/Python SDK labs do not use. Check its [current azd requirements](https://learn.microsoft.com/azure/foundry/agents/how-to/install-cli-foundry-extensions) and update azd using the [installation instructions for your platform](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd). For a Windows installation managed by winget:

```powershell
winget upgrade microsoft.azd
```

Open a new terminal, return to the exploration project directory, and check `azd version`. If that template requires `azure.ai.agents`, install it and verify it is listed:

```powershell
azd extension install azure.ai.agents
azd extension list --installed
```

**Verify**: Retry initialization from the exploration project directory and confirm it completes:

```powershell
azd init --template Azure-Samples/ai-foundry-starter-basic
```

If dependency installation still fails, retain the full error for your provider or template maintainer and skip this optional exercise. Do not add the extension as a prerequisite for the core labs.

## Soft-deleted Foundry account

**Symptom**: `azd up` fails with `InvalidTemplateDeployment` and an inner error such as `FlagMustBeSetForRestore`: an account with the same name has been soft-deleted.

**Resolution**: A previous deletion can leave a soft-deleted Foundry account that still reserves its name. If the account belongs to your previous lab deployment and you do not need to recover it:

1. Use the subscription ID and account name from the error to find the deleted account:

    ```powershell
    $subscriptionId = "<subscription-id>"
    $accountName = "<account-name-from-error>"
    az cognitiveservices account list-deleted `
      --subscription $subscriptionId `
      --query "[?name=='$accountName'].{Name:name,Location:location,Id:id}" `
      -o table
    ```

1. Confirm the account belongs to your lab. Use its original resource group from the error and the location returned above.

    > **Warning**: Purging is irreversible and deletes the account's data and keys. Do not purge shared accounts or accounts you intend to recover.

    ```powershell
    az cognitiveservices account purge `
      --subscription $subscriptionId `
      --resource-group "<original-resource-group>" `
      --name $accountName `
      --location "<location-from-list>"
    ```

**Verify**: Repeat the `list-deleted` command and confirm the account is no longer listed. To resume deployment, identify your environment and retry:

```powershell
azd env list
azd up --environment "<environment-name>"
```

Use the same recovery steps if an earlier cleanup left this account soft-deleted. If purge is denied, see [Cleanup permission errors](#cleanup-permission-errors).

See [Recover or purge deleted Foundry resources](https://learn.microsoft.com/azure/ai-services/recover-purge-resources) and the [Azure CLI purge reference](https://learn.microsoft.com/cli/azure/cognitiveservices/account#az-cognitiveservices-account-purge).

## Model deployment or quota errors

**Symptom**: `azd up` fails because the requested model or SKU is unavailable, or the subscription has insufficient quota.

**Resolution**: Inspect the deployment error, then check model availability and quota in the region you selected:

```powershell
az cognitiveservices model list -l "<deployment-location>" -o json
az cognitiveservices usage list -l "<deployment-location>" -o table
```

For this repository's template, check the model, SKU, and capacity in `aiProjectDeploymentsJson` in `infra/main.bicep`. If needed, use a supported configuration within your available quota or ask your lab administrator for capacity. For a separate starter-template project, check that project's infrastructure configuration instead.

**Verify**: Rerun `azd up --environment "<environment-name>"` and confirm provisioning succeeds. If you changed the model deployment, use its resulting deployment name when setting `MODEL_NAME` in the lab.

These are diagnostics, not prerequisites. See the Azure CLI references for [model availability](https://learn.microsoft.com/cli/azure/cognitiveservices/model#az-cognitiveservices-model-list) and [quota usage](https://learn.microsoft.com/cli/azure/cognitiveservices/usage#az-cognitiveservices-usage-list).

## Entra application creation errors

**Symptom**: `az ad sp create-for-rbac` finds an existing application and reports `Insufficient privileges to complete the operation`.

**Resolution**: The application name may match an existing registration that you cannot manage. Do not modify or delete shared applications. If your tenant permits you to create applications, retry with a unique test name:

```powershell
$appName = "github-agent-evaluator-$([guid]::NewGuid().ToString('N').Substring(0,8))"
az ad sp create-for-rbac --name $appName --create-password false
```

A unique name does not grant permissions. If creation is still denied, ask your lab provider or tenant administrator to provision the application and service principal for GitHub Actions. Azure subscription roles do not automatically grant Entra application-management permissions.

**Verify**: After a successful creation, save the returned `appId` and `tenant`, then continue with the lab's role assignment and federated credential steps using those values. Do not continue with output from a failed command.

## Python console encoding errors

**Symptom**: A Python script on Windows raises `UnicodeEncodeError` or a `charmap` codec error while printing progress or trace characters.

**Resolution**: Enable UTF-8 console output in the same terminal, then rerun the failed script:

```powershell
$env:PYTHONIOENCODING = "utf-8"
```

**Verify**: Confirm the script runs past the failing output. The evaluation script uses plain-text status messages and does not normally need this workaround. Console output encoding is separate from saving the `.env` file as UTF-8.

## Cleanup permission errors

**Symptom**: Resource deletion or purge fails with `AuthorizationFailed`, or `az ad app delete` reports insufficient privileges.

**Resolution**: Confirm that you are signed in to the intended subscription and tenant:

```powershell
az account show --query "{Subscription:id,Tenant:tenantId}" -o table
```

If these values do not match your lab environment, sign in with the correct account before retrying. Otherwise:

- **Foundry account purge**: Resource-group access alone may not be sufficient. Ask your lab administrator to purge the specific account or provide the required `Microsoft.CognitiveServices/locations/resourceGroups/deletedAccounts/delete` permission. A Contributor assignment used for purge must be at subscription scope; see the [purge permission requirements](https://learn.microsoft.com/azure/ai-services/recover-purge-resources#purge-a-deleted-resource).
- **Entra app deletion**: Azure subscription roles do not grant permission to manage Entra app registrations. Ask the application's owner or your tenant administrator to remove only the test application you created. Do not delete a pre-existing or shared application to resolve a name collision.

`--force` skips confirmation; it does not grant deletion permissions.

**Verify**: After permissions are resolved, retry only the failed cleanup command:

- For resource deletion, confirm the lab resource group is gone in the Azure portal.
- For account purge, confirm the account is no longer returned by `az cognitiveservices account list-deleted --subscription "<subscription-id>"`.
- For app deletion, confirm the test app is no longer listed under active app registrations in the Microsoft Entra admin center.

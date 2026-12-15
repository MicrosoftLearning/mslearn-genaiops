---
lab:
    title: 'Automated evaluation with cloud evaluators'
    description: 'Scale quality testing with automated cloud evaluators for systematic evaluation of AI agents'
    level: 300
    duration: 40 minutes
---

# Automated evaluation with cloud evaluators

This exercise takes approximately **40 minutes**.

Allow additional waiting time for cloud evaluations. The local run, manual workflow run, and pull request workflow run each submit a separate evaluation, which can take 15-60+ minutes.

> **Note**: This lab assumes a pre-configured lab environment with Visual Studio Code, Azure CLI, and Python already installed.

## Introduction

In this exercise, you'll use Microsoft Foundry's cloud evaluators to automatically assess quality at scale for the Adventure Works Trail Guide Agent. You'll run evaluations against a large test dataset (89 query-response pairs) to validate quality metrics and establish an automated evaluation pipeline for future changes.

**Scenario**: You're operating the Adventure Works Trail Guide Agent. You want to evaluate it against a large test dataset (89 query-response pairs) to validate quality metrics and establish an automated evaluation pipeline that can scale as your agent evolves.

You'll use the following evaluation criteria—automated at scale:

- **Intent Resolution**: Does the response fully address what the user asked?
- **Relevance**: Is the response appropriate and on-topic for the query?
- **Groundedness**: Are the claims factually accurate and based on domain knowledge?

## Set up the environment

To complete the tasks in this exercise, you need:

- Visual Studio Code
- Azure subscription with Microsoft Foundry access
- Git and [GitHub](https://github.com) account
- Python 3.9 or later
- Azure CLI and Azure Developer CLI (azd) installed

> **Tip**: If you haven't installed these prerequisites yet, see [Lab 00: Prerequisites](00-prerequisites.md) for installation instructions and links.

All steps in this lab will be performed using Visual Studio Code and its integrated terminal.

### Create repository from template

You'll start by creating your own repository from the template to practice realistic workflows.

1. In a web browser, navigate to the template repository on [GitHub](https://github.com) at `https://github.com/MicrosoftLearning/mslearn-genaiops`.
1. Select **Use this template** > **Create a new repository**.
1. Enter a name for your repository (e.g., `mslearn-genaiops`).
1. Set the repository to **Public** or **Private** based on your preference.
1. Select **Create repository**.

### Clone the repository in Visual Studio Code

After creating your repository, clone it to your local machine.

1. In Visual Studio Code, open the Command Palette by pressing **Ctrl+Shift+P**.
1. Type **Git: Clone** and select it.
1. Enter your repository URL: `https://github.com/[your-username]/mslearn-genaiops.git`
1. Select a location on your local machine to clone the repository.
1. When prompted, select **Open** to open the cloned repository in VS Code.

### Deploy Microsoft Foundry resources

Now you'll use the Azure Developer CLI to deploy all required Azure resources from the Bicep templates. Evaluation runs through the Python SDK; no Foundry azd extension is required.

1. In Visual Studio Code, open a terminal by selecting **Terminal** > **New Terminal** from the menu.

1. Authenticate with Azure Developer CLI:

    ```powershell
    azd auth login
    ```

    This opens a browser window for Azure authentication. Sign in with your Azure credentials.

1. Authenticate with Azure CLI:

    ```powershell
    az login
    ```

    Sign in with your Azure credentials when prompted.

    > ⚠️ **Important**
    > In some environments, the VS Code integrated terminal may crash or close during the interactive login flow.
    > If this happens, use device code authentication instead:
    > ```powershell
    > az login --use-device-code
    > ```

1. Provision resources:

    ```powershell
    azd up
    ```

    > **Note**: If provisioning fails because of model availability or quota, see [Model deployment or quota errors](#model-deployment-or-quota-errors) under Troubleshooting. These checks are not needed when provisioning succeeds.

    > **Tip**: To provision without the interactive prompts, create the environment first:
    > ```powershell
    > azd env new <env-name> --subscription <subscription-id> --location swedencentral
    > azd up --no-prompt
    > ```

    When prompted, provide:
    - **Environment name** (e.g., `dev`, `test`) - Used to name all resources
    - **Azure subscription** - Where resources will be created
    - **Location** - Azure region (recommended: Sweden Central)

    The command deploys the infrastructure from the `infra\` folder, creating:
    - **Resource Group** - Container for all resources
    - **Foundry (AI Services)** - The resource that hosts your judge model deployment
    - **Foundry Project** - Your workspace for creating and managing prompts
    - **Log Analytics Workspace** - Collects logs and telemetry data
    - **Application Insights** - Monitors performance and usage

    This exercise does not use container-hosted agents. The template disables their container registry and capability host by default.

1. Create a `.env` file with the environment variables:

    ```powershell
    azd env get-values | Out-File .env -Encoding utf8
    ```

    > ⚠️ **Important – File Encoding**
    >
    > `Out-File -Encoding utf8` is used instead of `> .env` because the redirect writes **UTF-16 LE** in Windows PowerShell 5.1, which causes the variables to be read incorrectly.
    >
    > If you used the redirect, make sure the `.env` file is saved using **UTF-8** encoding.
    >
    > In editors like **VS Code**, check the encoding indicator in the bottom-right corner.  
    > If it shows **UTF-16 LE** (or any encoding other than UTF-8), click it, choose **Save with Encoding**, and select **UTF-8**.
    >
    > Using the wrong encoding may cause environment variables to be read incorrectly.

    This creates a `.env` file in your project root with all the provisioned resource information.

### Install Python dependencies

With your Azure resources deployed, install the required Python packages.

1. In the VS Code terminal, create and activate a virtual environment:

    ```powershell
    python -m venv .venv
    .venv\Scripts\Activate.ps1
    ```

1. Install the required dependencies:

    ```powershell
    python -m pip install -r requirements.txt
    ```

    This installs necessary dependencies including:
    - `azure-ai-projects` - SDK for working with Microsoft Foundry
    - `azure-identity` - Azure authentication
    - `python-dotenv` - Load environment variables

1. Add the agent configuration to your `.env` file:

    Open the `.env` file in your repository root and add:

    ```
    AGENT_NAME="trail-guide"
    MODEL_NAME="<model_name>"
    ```

    > **Note**: Set `MODEL_NAME` to the model deployment you created during provisioning.

1. On Windows, set the console encoding for this terminal session:

    ```powershell
    $env:PYTHONIOENCODING = "utf-8"
    ```

    `evaluate_agent.py` prints a `✓` character in its progress output. Python on Windows encodes stdout using the system code page (cp1252) and the script stops partway through with:

    ```
    Error: 'charmap' codec can't encode character '✓' in position 2: character maps to <undefined>
    ```

    The failure happens after the dataset upload, so it can look like an upload or permissions problem when it is purely an encoding one.

## Understand the evaluation workflow

Cloud evaluation follows a structured workflow:

```text
1. Prepare Dataset
          ↓
2. Define Evaluation Criteria (Evaluators)
          ↓
3. Create Evaluation Definition
          ↓
4. Run Evaluation against Dataset
          ↓
5. Poll for Completion
          ↓
6. Retrieve & Interpret Results
          ↓
7. Analyze and Document Findings
```

### Dataset preparation

The repository includes `data/trail_guide_evaluation_dataset.jsonl` with 89 pre-generated query-response pairs covering diverse hiking scenarios. Each entry includes:

- `query`: User question
- `response`: Agent-generated answer
- `ground_truth`: Reference answer for accuracy comparison

This is an evaluation of **saved responses**, following the [SDK dataset evaluation workflow](https://learn.microsoft.com/azure/foundry/observability/how-to/cloud-evaluation-datasets). The script does not invoke your deployed Trail Guide Agent. `MODEL_NAME` selects the judge model, not the model that generated the saved responses. To assess a changed prompt or agent, first generate updated responses and register them under a new dataset version.

### Evaluators

You'll use Microsoft Foundry's built-in quality evaluators:

| Evaluator | Measures | Output | Use Case |
|-----------|----------|--------|----------|
| **Intent Resolution** | Query intent addressed | 1-5 score | Ensure user needs are met |
| **Relevance** | Response addresses query | 1-5 score | Validate query-response alignment |
| **Groundedness** | Factual accuracy | 1-5 score | Ensure reliable information |

All evaluators use the configured judge model as an LLM judge and return the following results. Example output below uses GPT-5.1; your deployment and scores may differ:

- **Score**: 1-5 scale (5 = excellent)
- **Label**: Pass/Fail based on threshold (default: 3)
- **Reason**: Explanation of the score
- **Threshold**: Configurable pass/fail cutoff

## Run cloud evaluation

### Verify the evaluation dataset

First, examine the prepared dataset structure.

1. View the first few entries in the dataset:

    ```powershell
    Get-Content data/trail_guide_evaluation_dataset.jsonl -Head 3
    ```

    Output:
    ```json
    {"query": "What essential gear do I need for a summer day hike?", "response": "For a summer day hike, essential gear includes: proper hiking boots with good ankle support, moisture-wicking clothing in layers, a daypack (20-30L), 2 liters of water, high-energy snacks, sun protection (hat, sunglasses, sunscreen SPF 30+), a basic first aid kit, map and compass or GPS device, headlamp with extra batteries, and a whistle for emergencies...", "ground_truth": "Essential day hike gear includes footwear, water, food, sun protection, navigation tools, first aid, and emergency supplies."}
    {"query": "How much water should I bring on a 5-mile hike?", "response": "For a 5-mile hike, plan to bring at least 1-2 liters of water...", "ground_truth": "Bring 1-2 liters of water for a 5-mile hike, adjusting for weather and terrain."}
    ```

1. Count total entries in the dataset:

    ```powershell
    (Get-Content data/trail_guide_evaluation_dataset.jsonl).Count
    ```

    Expected: 89 entries

### Understand the evaluation pipeline

The repository includes a complete evaluation script that handles the entire cloud evaluation workflow. This all-in-one approach simplifies both local execution and CI/CD automation.

**Script: Complete Evaluation** (`src/evaluators/evaluate_agent.py`)

The script performs all evaluation steps automatically:

1. **Upload Dataset** - Uploads the JSONL dataset to Microsoft Foundry
2. **Define Evaluation** - Creates evaluation definition with quality evaluators (Intent Resolution, Relevance, Groundedness)
3. **Run Evaluation** - Starts the cloud evaluation run
4. **Poll for Completion** - Waits for evaluation to complete. For 89 items, 15-60+ minutes is common depending on model capacity, quota, and regional demand.
5. **Display Results** - Retrieves and shows scoring statistics

This single-script approach makes it easy to run evaluations both locally during development and automatically in CI/CD pipelines.

### Run cloud evaluation

Execute the complete evaluation pipeline with one command.

1. **Run the evaluation**

    Run the evaluation script to execute the complete evaluation pipeline:

    ```powershell
    python src/evaluators/evaluate_agent.py
    ```

    Expected output:

    ```
    ================================================================================
     Trail Guide Agent - Cloud Evaluation
    ================================================================================

    Configuration:
      Project: https://<account>.services.ai.azure.com/api/projects/<project>
      Model: gpt-5.1
      Dataset: trail-guide-evaluation-dataset (v1)

    ================================================================================
    Step 1: Uploading evaluation dataset
    ================================================================================

    Dataset: trail_guide_evaluation_dataset.jsonl
    Uploading...

    ✓ Dataset uploaded successfully
      Dataset ID: file-abc123xyz

    ================================================================================
    Step 2: Creating evaluation definition
    ================================================================================

    Configuration:
      Judge Model: gpt-5.1
      Evaluators: Intent Resolution, Relevance, Groundedness

    Creating evaluation...

    ✓ Evaluation definition created
      Evaluation ID: eval-def456uvw

    ================================================================================
    Step 3: Running cloud evaluation
    ================================================================================

    ✓ Evaluation run started
      Run ID: run-ghi789rst
      Status: running

    This may take 15-60+ minutes for 89 items depending on capacity and quota...

    ================================================================================
    Step 4: Polling for completion
    ================================================================================
      [487s] Status: running

    ✓ Evaluation completed successfully
      Total time: 512 seconds

    ================================================================================
    Step 5: Retrieving results
    ================================================================================

    Evaluation Summary
      Report URL: https://<account>.services.ai.azure.com/projects/<project>/evaluations/...

    Average Scores (1-5 scale, threshold: 3)
      Intent Resolution: 4.52 (n=89)
      Relevance:         4.41 (n=89)
      Groundedness:      4.18 (n=89)

    Pass Rates (score >= 3)
      Intent Resolution: 96.0%
      Relevance:         95.5%
      Groundedness:      91.0%

    ================================================================================
    Cloud evaluation complete
    ================================================================================

    Next steps:
      1. Review detailed results in Microsoft Foundry portal
      2. Analyze patterns in successful and failed evaluations
      3. Document key findings and recommendations
    ```

    > **Note**: Evaluation runtime varies based on dataset size, model capacity, regional demand, and quota. For 89 items, 15-60+ minutes is not unusual, and constrained environments can take longer. If the script remains in `polling for completion` without an error, the cloud evaluation is usually still running.

    > **Tip**: For an initial smoke test, create a separate UTF-8 JSONL file containing five complete records. In `src/evaluators/evaluate_agent.py`, point `dataset_path` to this file and choose a distinct `dataset_name`, such as `trail-guide-smoke-test`. Keep the original dataset unchanged and restore the script's full-dataset settings afterward. Whenever dataset contents change, use a new `dataset_version`; otherwise, the script can reuse the previously uploaded data. Smoke-test runtime also depends on capacity and quota.

    > **Note**: If the first upload fails immediately after `azd up`, allow time for role assignments to propagate and retry. A `ConnectionResetError(10054)` can also indicate a network or proxy problem; it does not by itself identify a permissions issue.

1. **Commit the results file**

    The script writes a summary to `evaluation_results.txt` in your project root. Commit this file if you want to keep the local evaluation summary in source control:

    If Git reports `Author identity unknown`, configure your identity once before committing:

    ```powershell
    git config --global user.name "Your GitHub Username"
    git config --global user.email "your-email@example.com"
    ```

    ```powershell
    git add evaluation_results.txt
    git commit -m "Add evaluation results"
    git push
    ```

### Automate with GitHub Actions

The evaluation script integrates with GitHub Actions to automatically run evaluations on pull requests that modify agent code, and post results as a PR comment.

This demonstrates automating the saved-response evaluation. An agent-code change triggers the workflow but does not regenerate the dataset. The workflow reports quality scores; it does not reject a change solely because a score is below the reporting threshold.

1. **Uncomment the PR trigger in the workflow**

    In the template repository, the pull request trigger is commented out by default. Open `.github/workflows/evaluate-agent.yml` and uncomment the `pull_request` trigger before testing the PR flow.

    Change this:

    ```yaml
    on:
      # pull_request:
      #   branches: [main]
      #   paths:
      #     - 'src/agents/trail_guide_agent/**'
      workflow_dispatch:
    ```

    To this:

    ```yaml
    on:
      pull_request:
        branches: [main]
        paths:
          - 'src/agents/trail_guide_agent/**'
      workflow_dispatch:
    ```

    Save the file, commit it, and push the workflow change to `main` before testing. Manual dispatch requires the workflow to be present on the default branch.

1. **Configure Azure authentication**

    > **Important - Tenant alignment**
    >
    > Before creating the service principal, make sure your Azure CLI session is using the same tenant as the subscription that holds your Foundry resources:
    > ```powershell
    > az account show --query "{subscription:id, tenant:tenantId}" -o table
    > ```
    > If needed, switch to the correct tenant and subscription before continuing. Creating the app in the wrong tenant is a common cause of OIDC sign-in failures later.

    Create a service principal for GitHub Actions:

    ```powershell
    az ad sp create-for-rbac --name "github-agent-evaluator" --create-password false
    ```

    Save the `appId` and `tenant` values from the output. The workflow below uses OIDC federated credentials. The `--create-password false` is included as your Entra ID tenant might have applied basline security mode defaults, specifically `Block new password credentials in apps` which would throw a policy error.

    > **Note**: On current Azure CLI versions this command creates the app and service principal **without any role assignment**, so the role assignment below is required rather than additive.

    Assign the **Foundry User** role so the service principal can call the Foundry project API:

    ```powershell
    az role assignment create `
      --assignee "<appId>" `
      --role "Foundry User" `
      --scope "/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.CognitiveServices/accounts/<ai-account-name>"
    ```

    > **Note**: Use the `AZURE_SUBSCRIPTION_ID`, `AZURE_RESOURCE_GROUP`, and `AZURE_AI_ACCOUNT_NAME` values from your `.env` file to fill in the scope. If your workflow later fails during dataset upload with a permission error, verify the role assignment at this Cognitive Services account scope.

    > **Tip**: Run this in **PowerShell**, not Git Bash. Git Bash rewrites the leading `/subscriptions/...` scope into a Windows path, and the command fails with `MissingSubscription`. If the directory lookup for `--assignee` also fails, pass the object ID instead:
    > ```powershell
    > $objectId = az ad sp show --id "<appId>" --query id -o tsv
    > az role assignment create `
    >   --assignee-object-id $objectId `
    >   --assignee-principal-type ServicePrincipal `
    >   --role "Foundry User" `
    >   --scope "/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.CognitiveServices/accounts/<ai-account-name>"
    > ```

    Verify the assignment before continuing:

    ```powershell
    az role assignment list --all --assignee "<appId>" --query "[].{role:roleDefinitionName,scope:scope}" -o table
    ```

    Create two federated credentials so the workflow can authenticate via OIDC for both manual runs and pull requests. GitHub sends a different token subject for each trigger type, so one credential is required per subject.

    **Credential 1 — manual runs and pushes to main:**

    Create `federated-credential.json`:

    ```json
    {
      "name": "github-actions",
      "issuer": "https://token.actions.githubusercontent.com",
      "subject": "repo:<your-org>/<your-repo>:ref:refs/heads/main",
      "audiences": ["api://AzureADTokenExchange"]
    }
    ```

    ```powershell
    az ad app federated-credential create `
      --id "<appId>" `
      --parameters @federated-credential.json
    Remove-Item federated-credential.json
    ```

    **Credential 2 — pull requests:**

    Create `federated-credential-pr.json`:

    ```json
    {
      "name": "github-actions-pr",
      "issuer": "https://token.actions.githubusercontent.com",
      "subject": "repo:<your-org>/<your-repo>:pull_request",
      "audiences": ["api://AzureADTokenExchange"]
    }
    ```

    ```powershell
    az ad app federated-credential create `
      --id "<appId>" `
      --parameters @federated-credential-pr.json
    Remove-Item federated-credential-pr.json
    ```

    > **Important**: Replace `<your-org>/<your-repo>` with your exact GitHub username and repository name. Both values are case-sensitive. If either credential is missing, the workflow will fail with an `AADSTS700213` authentication error for that trigger type.

    **If your repository issues immutable subject claims:**

    Current GitHub repositories may present a subject that embeds numeric owner and repository IDs, for example `repo:myuser@231288280/myrepo@1375878516:ref:refs/heads/main`. The subjects above then do not match and the workflow fails with `AADSTS700213` even though both credentials exist.

    Read the subject GitHub actually sent from the failed run's log:

    ```powershell
    gh run view <run-id> --repo <your-org>/<your-repo> --log | Select-String "subject claim"
    ```

    Then create one more credential per trigger type using that exact string:

    ```powershell
    @"
    {
      "name": "github-actions-immutable",
      "issuer": "https://token.actions.githubusercontent.com",
      "subject": "<subject exactly as printed in the run log>",
      "audiences": ["api://AzureADTokenExchange"]
    }
    "@ | Set-Content fc-main.json -Encoding utf8

    az ad app federated-credential create --id "<appId>" --parameters "@fc-main.json"
    Remove-Item fc-main.json
    ```

    Repeat for the pull request subject, which uses the same `repo:<owner>@<id>/<repo>@<id>` prefix followed by `:pull_request`. An app can hold multiple federated credentials, so keeping both forms is fine.

1. **Configure GitHub Secrets**

    Add the following secrets to your repository under **Settings → Secrets and variables → Actions → New repository secret**:

    | Secret Name                    | Where to find it                                        |
    |--------------------------------|---------------------------------------------------------|
    | `AZURE_CLIENT_ID`              | `appId` from `az ad sp create-for-rbac` output          |
    | `AZURE_TENANT_ID`              | `tenant` from `az ad sp create-for-rbac` output         |
    | `AZURE_SUBSCRIPTION_ID`        | `AZURE_SUBSCRIPTION_ID` in your `.env` file             |
    | `AZURE_AI_PROJECT_ENDPOINT`    | `AZURE_AI_PROJECT_ENDPOINT` in your `.env` file         |

    Add a repository variable (not secret) for the model name. The workflow falls back to `gpt-5.1`, so this is required whenever you deployed a different model:
    - **Settings → Secrets and variables → Actions → Variables → New repository variable**
    - Name: `MODEL_NAME`, Value: the model deployment you created during provisioning

    The same configuration from the command line:

    ```powershell
    gh secret set AZURE_CLIENT_ID --body "<appId>"
    gh secret set AZURE_TENANT_ID --body "<tenant>"
    gh secret set AZURE_SUBSCRIPTION_ID --body "<subscription-id>"
    gh secret set AZURE_AI_PROJECT_ENDPOINT --body "<project-endpoint>"
    gh variable set MODEL_NAME --body "<model-deployment-name>"
    ```

1. **Test the workflow manually**

    Before testing with a PR, verify the workflow runs successfully with a manual trigger:

    1. Go to your repository on GitHub
    1. Navigate to **Actions → Evaluate Trail Guide Agent**
    1. Click **Run workflow**, select `main`, and click **Run workflow**
    1. Wait for the run to complete and verify it passes

    > **Note**: The GitHub Actions run executes the same cloud evaluation as the local script, so 15-60+ minute runtimes are possible here as well.

1. **Test with a pull request**

    The workflow runs automatically when a PR modifies files under `src/agents/trail_guide_agent/`. To test it, create a branch, make a small change, and open a PR:

    ```powershell
    git checkout -b test/trigger-evaluation
    # Make a small change to any agent file, for example:
    code src/agents/trail_guide_agent/prompts/v1_instructions.txt
    git add .
    git commit -m "test: trigger evaluation workflow"
    git push origin test/trigger-evaluation
    ```

    Then open a pull request from `test/trigger-evaluation` → `main` on GitHub. The workflow will start automatically.

1. **View results in the PR**

    Once the workflow completes, a comment is posted to your PR with:
    - Evaluation scores and pass rates for each criterion
    - Evaluation summary in a collapsible section (full execution logs remain in Actions)
    - Link to detailed results in the Microsoft Foundry portal

### Review results in Azure portal

Examine detailed evaluation results in the Microsoft Foundry portal.

1. Open the Report URL printed in the script output in your browser.

1. In the Microsoft Foundry portal, view:
   - **Aggregate metrics**: Overall pass rates and score distributions
   - **Individual test results**: Score, label (pass/fail), and reasoning for each query-response pair
   - **Evaluator details**: How each evaluator scored each response

1. Filter results:
   - View only failed items (score < 3)
   - Sort by specific evaluators
   - Search for specific queries

1. Identify patterns:
   - Which types of queries score lowest?
   - Are there consistent reasoning themes in failures?
   - Do certain evaluators flag more issues than others?

### Analyze evaluation results

Document your findings and create an analysis report.

1. Create a results directory:

    ```powershell
    New-Item -ItemType Directory -Path experiments/automated -Force
    New-Item -ItemType File -Path experiments/automated/evaluation_analysis.md
    ```

1. Add your evaluation analysis. The numbers and conclusions below are illustrative: replace them with your actual item count, judge deployment, runtime, scores, and findings.

    ```markdown
    # Cloud Evaluation Analysis: Trail Guide Agent
    
    ## Evaluation Summary
    
    Evaluated: 89 test cases  
    Time: [Your measured runtime]
    Scoring: [Your judge deployment] as an LLM judge (1-5 scale)
    
    | Evaluator | Average Score | Pass Rate | Assessment |
    |-----------|---------------|-----------|------------|
    | Intent Resolution | 4.52 | 96.0% | Excellent intent understanding |
    | Relevance | 4.41 | 95.5% | High query-response alignment |
    | Groundedness | 4.18 | 91.0% | Good factual accuracy |
    | **Average** | **4.37** | **94.2%** | **High Quality Overall** |
    
    ## Key Findings
    
    ### Strengths
    
    - High average scores across all quality dimensions (>4.0)
    - Excellent intent resolution shows queries are well understood
    - Strong relevance indicates appropriate query-response alignment
    - Pass rates above 90% demonstrate consistent quality
    
    ### Areas for Improvement
    
    - Groundedness slightly lower than other metrics (4.18)
    - Review failed cases (5-10%) to identify common patterns
    - Consider if certain query types need prompt refinement
    
    ### Failed Evaluations Analysis
    
    Review the 5-10% of responses that scored below threshold:
    
    - **Common failure patterns**: [Document patterns you observe]
    - **Query types affected**: [Identify if certain topics are problematic]
    - **Recommended improvements**: [Suggest prompt or agent changes]
    
    ## Automated Evaluation Benefits
    
    - **Scales** to hundreds/thousands of items efficiently
    - **Consistent** scoring criteria across all evaluations
    - **Asynchronous** execution (runtime depends on model capacity and quota)
    - **Repeatable** and trackable over time
    - **CI/CD ready** for integration into deployment pipelines
    - **Detailed reasoning** provided for each score
    
    ## Recommended Use Cases
    
    | Scenario | Recommended Approach | Rationale |
    |----------|---------------------|-----------|
    | Testing new prompts (50+ queries) | **Automated** | Scale, speed, consistency |
    | Continuous integration testing | **Automated** | Fast feedback in pipelines |
    | Baseline establishment | **Automated** | Quantifiable metrics at scale |
    | Production monitoring (ongoing) | **Automated** | Continuous quality tracking |
    | Investigating edge cases | **Manual review** | Deep dive into specific failures |
    
    ## Next Steps
    
    1. Generate fresh responses before evaluating agent changes
    2. Set up automated evaluation in CI/CD pipeline
    3. Define and implement a quality gate before using scores to block deployments
    4. Schedule regular evaluations to track quality over time
    5. Investigate and address patterns in failed evaluations
    ```

1. Save the file and commit your analysis:

    ```powershell
    git add experiments/automated/
    git commit -m "Complete automated evaluation analysis"
    ```

## Compare evaluation configurations (Optional)

### Investigation goal

Explore how different evaluator configurations affect scoring and identify optimal thresholds for pass/fail decisions.

### Experiment with threshold adjustments

1. In `retrieve_and_display_results` in `src/evaluators/evaluate_agent.py`, locate the `v >= 3` calculation. Change the reporting cutoff and matching summary labels together. This changes the locally calculated pass rates, not the evaluator's scores or portal labels.

1. Compare reporting at stricter cutoffs (e.g., 4.0 instead of 3.0). If you rerun evaluation, allow for variation in LLM-judge scores.

1. Document impact on pass rates and false positive/negative tradeoffs.

Create `experiments/automated/threshold_analysis.md` with:

- Pass rate comparison at different thresholds
- Recommendation for production threshold settings
- Justification based on risk tolerance

## Evaluate model comparison (Optional)

### Investigation goal

Compare saved responses from your baseline model and another lower-cost regional model, if one is available in your environment, to understand quality-cost tradeoffs for your specific use case.

### Run evaluation on responses from an alternate regional model

1. Generate 89 responses from a lower-cost model that is available in your region for the same queries.

1. Run cloud evaluation on both sets using the same judge deployment and criteria. Point `dataset_path` to the appropriate JSONL file and give each response set a distinct dataset name or version so an existing upload is not reused.

1. Compare quality scores to quantify the quality-cost tradeoff.

Create `experiments/automated/model_comparison.md` with:

- Side-by-side quality score comparison
- Cost analysis (estimate based on token usage)
- Validated recommendation: Which model for which use cases

## Clean up resources

The resources you provisioned continue to bill after the exercise ends. When you're finished, delete them.

1. Remove everything the template created:

    ```powershell
    azd down --purge --force
    ```

    `--purge` matters for the Foundry (AI Services) account: without it the account is soft-deleted and its name remains reserved.

1. Remove the service principal if you created one for GitHub Actions:

    ```powershell
    az ad sp delete --id "<appId>"
    ```

## Troubleshooting

### Model deployment or quota errors

**Symptom**: `azd up` fails because the requested model or SKU is unavailable, or the subscription has insufficient quota.

**Resolution**: Inspect the deployment error first. If it concerns model availability or quota, use the following Azure CLI diagnostics for your deployment region (replace `swedencentral` if you selected another region):

```powershell
az cognitiveservices model list -l swedencentral -o json
az cognitiveservices usage list -l swedencentral -o table
```

The template currently requests `gpt-5-mini` on `GlobalStandard`. Check that both the model and SKU are supported and that the subscription has enough quota. If needed, update `aiProjectDeploymentsJson` in `infra/main.bicep` to a supported configuration and rerun `azd up`. Set `MODEL_NAME` to the resulting deployment name when configuring the judge model.

These are troubleshooting commands, not prerequisites for running evaluations. See the Azure CLI references for [model availability](https://learn.microsoft.com/cli/azure/cognitiveservices/model#az-cognitiveservices-model-list) and [quota usage](https://learn.microsoft.com/cli/azure/cognitiveservices/usage#az-cognitiveservices-usage-list).

### Script stops with a `charmap` codec error

**Symptom**: `Error: 'charmap' codec can't encode character '✓' in position 2: character maps to <undefined>`.

**Resolution**: Set `$env:PYTHONIOENCODING = "utf-8"` before running the script. This is an encoding failure in the progress output on Windows, not an Azure error.

### Evaluation completes but reports "No scores returned"

**Symptom**: The run finishes with `Errored items: 0`, the Foundry portal shows scores, but the script prints `No scores returned`.

**Resolution**: Ensure `retrieve_and_display_results` reads scores from `item.results`, where each entry carries `metric` (or `name`) and a numeric `score`. Older copies of the script read `item.evaluator_outputs`, which the Evals API does not return.

### `MissingSubscription` from `az role assignment create`

**Symptom**: `(MissingSubscription) The request did not have a subscription or a valid tenant level resource provider.`

**Resolution**:
- Run the command in **PowerShell**. Git Bash rewrites the leading `/subscriptions/...` scope into a Windows path
- If the directory lookup for `--assignee` fails, use `--assignee-object-id` together with `--assignee-principal-type ServicePrincipal`

### Push to your own repository is rejected

**Symptom**: `remote unpack failed: index-pack failed` when pushing.

**Resolution**: Check the preceding Git error for the cause. Run `git rev-parse --is-shallow-repository`; if it returns `true`, run `git fetch --unshallow` and retry. Otherwise, check connectivity and confirm that `origin` points to your own repository.

### Evaluation taking longer than expected

**Symptom**: Evaluation runs for 20+ minutes or appears stuck.

**Resolution**:
- Check Azure OpenAI quota and rate limits in Azure portal
- Verify the model deployment has enough capacity in the selected region; low-capacity deployments can stay in `running` for a long time without surfacing an immediate error
- Reduce dataset size for initial testing (e.g., first 50 entries)
- Check the Microsoft Foundry portal to confirm the evaluation run is still active before cancelling the script locally
- If timeout occurs, cancel and restart with smaller batch

### Authentication errors

**Symptom**: `401 Unauthorized` or `403 Forbidden` errors.

**Resolution**:
- Run `az login` to refresh Azure credentials
- Verify the service principal has the **Foundry User** role at the CognitiveServices account scope, as assigned above. A management-plane role alone does not establish access to the dataset and evaluation APIs
- Check `AZURE_AI_PROJECT_ENDPOINT` in `.env` file is correct and includes `/api/projects/<project>`
- If the first run happens immediately after `azd up`, wait 1-2 minutes and retry once so the role assignment can propagate

### OIDC app created in the wrong tenant

**Symptom**: OIDC login fails with errors such as `AADSTS70025` or the workflow cannot find the expected subscription.

**Resolution**:
- Run `az account show --query "{subscription:id, tenant:tenantId}" -o table` and confirm the tenant matches the subscription that contains your Foundry resources
- If the app or service principal was created in the wrong tenant, recreate it in the correct tenant and update `AZURE_TENANT_ID` in GitHub Secrets
- Recreate any federated credentials on the app registration after recreating the app or service principal

### OIDC client assertion expires (`AADSTS700024`)

**Symptom**: A long-running workflow fails while acquiring a token with `Client assertion is not within its valid time range`.

**Resolution**: This concerns the assertion used for sign-in, not evaluation quality. Obtain a fresh OIDC sign-in before retrying authenticated operations. If an evaluation was already submitted, inspect that run in Foundry before starting another. Increasing an Entra access-token lifetime does not extend an assertion issued by GitHub; see [configurable token lifetimes](https://learn.microsoft.com/entra/identity-platform/configurable-token-lifetimes) for what those policies control.

### OIDC login fails on PR workflows (`AADSTS700213`)

**Symptom**: Workflow succeeds when triggered manually but fails with `AADSTS700213: No matching federated identity record found` when triggered by a pull request.

**Resolution**:

GitHub sends a different OIDC subject depending on the trigger event:
- `workflow_dispatch` or `push` on main → subject is `repo:<org>/<repo>:ref:refs/heads/main`
- `pull_request` → subject is `repo:<org>/<repo>:pull_request`

You need **two** federated credentials, one per subject.

Repositories that issue immutable subject claims present a third shape, embedding numeric owner and repository IDs (`repo:<owner>@<owner-id>/<repo>@<repo-id>:...`). Read the subject from the failed run with `gh run view <run-id> --repo <your-org>/<your-repo> --log | Select-String "subject claim"` and create a credential matching it exactly.

Create the missing PR credential:

```powershell
# Create federated-credential-pr.json
@"
{
  "name": "github-actions-pr",
  "issuer": "https://token.actions.githubusercontent.com",
  "subject": "repo:<your-org>/<your-repo>:pull_request",
  "audiences": ["api://AzureADTokenExchange"]
}
"@ | Set-Content federated-credential-pr.json

az ad app federated-credential create `
  --id "<appId>" `
  --parameters @federated-credential-pr.json

Remove-Item federated-credential-pr.json
```

### Evaluator scoring seems inconsistent

**Symptom**: Automated scores differ significantly from expected manual scores.

**Resolution**:
- Review evaluator reasoning in Azure portal to understand scoring logic
- Check if query-response pairs have sufficient context for evaluation
- Verify `ground_truth` field provides appropriate factual reference
- Consider that LLM judges may prioritize different aspects than humans

### Rate limit errors during evaluation

**Symptom**: Evaluation fails with `429 Too Many Requests` errors.

**Resolution**:
- Check Azure OpenAI deployment tokens-per-minute (TPM) quota
- Increase quota in Azure portal if needed
- Split large datasets into smaller batches
- Add retry logic with exponential backoff

## Next steps

- Continue to [Lab 05: Monitor and trace your generative AI agent](05-monitoring-tracing.md) to track production agent performance with Application Insights
- Explore [Lab 06: Optimize with fine-tuning](06-optimize-finetuning.md)

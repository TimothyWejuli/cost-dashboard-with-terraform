# Build Azure Cost Alerts with Terraform

Cost visibility and automated budget alerts for an Azure subscription. Terraform deploys a monthly budget, an alert action group, a Logic App, and a Log Analytics workspace. The Logic App sends a custom alert email, and an Azure Workbook shows month-to-date spend by resource group.

**Video walkthrough:** [Build Azure Cost Alerts with Terraform (Loom)](https://www.loom.com/share/cdaa2501aae549e1852485cb4497f94e)

---

## The Business Problem This Lab Solves

Teams often run many Azure resources across several projects. Without guardrails, nobody notices spending until the invoice arrives, and by then the money is gone. Finance and engineering both need two things:

1. **Early warning** when spend crosses a set share of the budget, sent to the people who can act on it.
2. **Visibility** into which resource groups are driving cost, so the right owner can clean up or right-size.

This lab builds both, and puts the core controls in code so the setup can be repeated in any subscription.

## How This Lab Solves It

| Business challenge | Solution in this lab | Proof |
|---|---|---|
| Repeatable cost controls, not one-off portal clicks | Terraform deploys the resource group, Log Analytics workspace, action group, budget, Logic App, and subscription diagnostic setting | [Terraform apply](#1-deploy-the-foundation-with-terraform): `Apply complete! Resources: 6 added` |
| Know when spend crosses a threshold | Monthly $200 subscription budget with alerts at 25%, 50%, and 100% of actual cost | [Budget](#2-verify-the-budget-and-thresholds): three alert rows of $50, $100, and $200, each tied to the action group. In place; no real threshold has fired yet |
| Get alerts to the right people | Action group with a verified email receiver plus a Logic App action | [Action group](#3-connect-the-alert-email-and-logic-app): email shows Verified, and the Logic App action `la-webhook` is attached |
| A customizable alert, not just the default email | Logic App with an HTTP request trigger and an Office 365 Outlook "Send an email (V2)" action | [Run history](#4-build-the-logic-app-alert-workflow): 3 successful runs, 0 failed, plus the custom email carrying the alert payload |
| See where money is going | Azure Workbook that calls the Cost Management Query API, grouped by resource group | [Workbook](#5-build-the-cost-visibility-dashboard): month-to-date cost for three resource groups that adds up to the budget's $1.70 evaluated spend |

> **What was tested and what is only in place:** The alert path from the action group to the Logic App to the email was tested with Azure Monitor's built-in sample notification. The budget thresholds are deployed and wired to the action group, but no real threshold has fired, because spend stayed at $1.70 of $200.

## Architecture

```mermaid
flowchart LR
    TF[Terraform] --> RG[rg-cost-dashboard]
    TF --> BUD[Subscription budget<br/>$200 / month<br/>25% · 50% · 100%]
    TF --> DIAG[Subscription diagnostic setting<br/>Administrative · Security · Policy]
    RG --> AG[Action group<br/>ag-cost-alerts]
    RG --> LA[Logic App<br/>la-cost-alert]
    RG --> LAW[Log Analytics workspace<br/>law-cost]
    RG --> WB[Workbook<br/>Cost Visibility Dashboard]
    BUD -- threshold crossed --> AG
    AG -- email --> OWNER[Owner inbox]
    AG -- HTTP POST --> LA
    LA -- Office 365 Outlook --> OWNER
    DIAG --> LAW
    WB -- Cost Management Query API --> COST[(Month-to-date cost<br/>by resource group)]
```

## Repository Layout

```text
.
├── README.md
├── terraform/
│   ├── main.tf                     # All resources
│   ├── variables.tf                # yourname, location, alert_email, tags
│   ├── outputs.tf                  # IDs and the Logic App endpoint
│   └── terraform.tfvars.example    # Copy to terraform.tfvars and fill in
├── workbook/
│   ├── cost-query.json             # Cost Management Query API request body
│   ├── resource-inventory.kql      # Resource Graph inventory query
│   └── logic-app-email-body.txt    # Email body expression for the Logic App
└── screenshots/
```

`terraform.tfvars`, the state files, and the `.terraform/` folder are excluded with `.gitignore`. They contain the alert email address and subscription details.

---

## Build Walkthrough

### 1. Deploy the foundation with Terraform

```powershell
cd terraform
Copy-Item terraform.tfvars.example terraform.tfvars   # then edit your values
az login
terraform init
terraform plan
terraform apply
```

`main.tf` defines six resources:

| Resource | Name | Purpose |
|---|---|---|
| `azurerm_resource_group` | `rg-cost-dashboard-<name>` | Holds the lab resources |
| `azurerm_log_analytics_workspace` | `law-cost-<name>` | Receives subscription activity logs (PerGB2018, 30-day retention) |
| `azurerm_monitor_action_group` | `ag-cost-alerts-<name>` | Sends alerts to the owner's email, using the common alert schema |
| `azurerm_consumption_budget_subscription` | `budget-cost-<name>` | $200 per month, with alerts at 25%, 50%, and 100% of actual cost |
| `azurerm_logic_app_workflow` | `la-cost-alert-<name>` | Logic App resource; the workflow steps are added in step 4 |
| `azurerm_monitor_diagnostic_setting` | `diag-sub-to-law` | Streams the Administrative, Security, and Policy logs to the workspace |

![Terraform apply output showing 6 resources added](screenshots/01-terraform-apply.png)

*`terraform apply` finished with 6 resources added and printed the outputs. Subscription IDs and the Logic App endpoint are blurred.*

![Resource group contents](screenshots/02-resource-group.png)

*The resource group holds the action group, Logic App, Log Analytics workspace, workbook, and the Office 365 API connection. The tags `environment: dev`, `managed_by: terraform`, and `project: cost-dashboard` come from `var.tags`.*

### 2. Verify the budget and thresholds

The budget is scoped to the subscription, so it appears under **Cost Management → Budgets** rather than inside the resource group.

![Budget with three alert thresholds](screenshots/06-budget.png)

*`budget-cost-Timothy` is a $200 monthly budget with $1.70 evaluated spend. Three actual-cost alerts at 25% ($50), 50% ($100), and 100% ($200) all route to `ag-cost-alerts-Timothy`, whose type shows "1 Email, 1 LogicApp".*

The thresholds are easy to adjust in `main.tf` to match a team's budget.

### 3. Connect the alert email and Logic App

Terraform creates the action group with an email receiver. I then added a **Logic App** action named `la-webhook` that points to `la-cost-alert-<name>`, so every alert also triggers the workflow.

![Action group with email and Logic App action](screenshots/03-action-group.png)

*The email receiver `owner-email` is Verified, and the Logic App action `la-webhook` is attached to `la-cost-alert-Timothy`.*

### 4. Build the Logic App alert workflow

In the **Logic app designer**:

1. **Trigger:** *When a HTTP request is received* (POST). Azure generates the callback URL after the first save.
2. **Action:** *Office 365 Outlook → Send an email (V2)*, signed in with a work or school mailbox.
   - **Subject:** `Azure Cost Alert — Budget Threshold Reached`
   - **Body:** the text `Azure budget alert received:` followed by the expression `string(triggerBody())`, which puts the full alert payload into the email (see `workbook/logic-app-email-body.txt`).

I tested it with the action group's **Test** feature, using a sample notification.

![Logic App run history](screenshots/04-logic-app-runs.png)

*The Logic App is Enabled with 1 trigger and 1 action. The last 24 hours show 3 successful runs and 0 failed.*

![Custom alert email with the alert payload](screenshots/05-custom-alert-email.png)

*The custom email arrived with the Common Alert Schema JSON in the body. The first message shows the earlier bug, where the body contained the webhook URL instead of the alert data; it is fixed in the last message. The payload is Azure's sample activity-log alert, so it proves the delivery path, not a real budget breach.*

### 5. Build the cost visibility dashboard

My first workbook query used Azure Resource Graph. It returned resource groups and locations but no cost data, so I added a second query that calls the **Cost Management Query API** directly.

In **Monitor → Workbooks → New**:

1. **Add parameters:** a parameter named `Subscription` of type *Subscription picker*, set to required.
2. **Add query:**
   - Data source: **Azure Resource Manager**
   - Http Method: `POST`
   - Path: `/subscriptions/{Subscription:id}/providers/Microsoft.CostManagement/query`
   - URL parameter: `api-version` = `2019-11-01`
   - Body: [`workbook/cost-query.json`](workbook/cost-query.json)
3. **Result Settings → JSON Path:** table `$.properties.rows`, with columns `Cost` = `$[0]`, `Resource Group` = `$[1]`, and `Currency` = `$[2]`.
4. Save the workbook as **Cost Visibility Dashboard** in the lab resource group.

![Workbook showing cost by resource group](screenshots/07-workbook-cost-by-rg.png)

*Month-to-date cost by resource group: `rg-cost-dashboard-timothy` cost $0. The remaining $1.70 came from two resource groups from a separate migration lab (about $1.35 and $0.35). The dashboard pointed straight to the resources driving the spend.*

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `TriggerRequestMethodNotValid: expected 'POST' and actual 'GET'` | Opening the Logic App callback URL in a browser sends a GET request | Leave the trigger on POST and test through the action group's **Test** button instead |
| The alert email contained the webhook URL instead of the alert details | The body field held the URL text, not the trigger output | Replace it with the expression `string(triggerBody())` from the expression editor |
| The workbook showed resource groups but no cost | Azure Resource Graph returns resource metadata, not billing data | Use the Azure Resource Manager data source to call the Cost Management Query API |
| `This query could not run because some parameters are not set. Please set: Subscription` | The query path uses `{Subscription:id}`, but no parameter had that name | Add a `Subscription` *Subscription picker* parameter above the query |
| The cost results showed as raw arrays (`Array_0`) | The API returns `columns` and `rows` as nested arrays | Switch Result Settings to **JSON Path** and map `$[0]`, `$[1]`, and `$[2]` |

## Security Notes

- **The Logic App callback URL is a secret.** Its `sig` query parameter authorizes anyone to trigger the workflow. Don't paste it into tickets, screenshots, or emails. If it leaks, regenerate the access key and re-save the Logic App action in the action group.
- **Keep personal values out of git.** `terraform.tfvars` holds the alert email, and the state files hold resource IDs, so `.gitignore` excludes them.

## Skills Demonstrated

- **Infrastructure as Code:** Terraform with the AzureRM provider 4.x, variables, outputs, tags, and a subscription-scoped data source
- **Cost governance:** Subscription budgets, threshold alerts, and month-to-date cost analysis
- **Monitoring and alerting:** Azure Monitor action groups, the Common Alert Schema, and diagnostic settings to Log Analytics
- **Automation:** Logic Apps with an HTTP trigger, the Office 365 Outlook connector, and workflow expressions
- **Reporting:** Azure Workbooks with parameters, Azure Resource Manager REST queries, and JSON Path result mapping
- **Troubleshooting:** HTTP method errors, payload mapping, and data-source selection

## What I'd Do Differently

The Logic App's trigger and email action, the action group's Logic App receiver, and the workbook were all built in the portal. A fresh `terraform apply` would bring back the empty Logic App, but not the working alert flow or the dashboard. Next time I would define them in Terraform with `azurerm_logic_app_trigger_http_request`, `azurerm_logic_app_action_custom`, a `logic_app_receiver` block on the action group, and `azurerm_application_insights_workbook`. Then the whole pipeline would deploy in one apply, and the callback URL would never need to be copied by hand.

## Follow-Up Labs

- Move the Logic App workflow and the workbook into Terraform (see above).
- Add a **cost by service** view by grouping the query on `ServiceName`.
- Post alerts to a Microsoft Teams channel from the Logic App.
- Test a real threshold by deploying a small budget that current spend will cross.
- Add a tagging policy and a scheduled teardown for lab resource groups, so leftover lab resources can't quietly add cost.

## Cleanup

Run these steps to remove the lab and stop any charges.

1. In the portal, delete the resources created outside Terraform from `rg-cost-dashboard-<name>`: the **Cost Visibility Dashboard** workbook and the **office365** API connection. AzureRM 4.x refuses to delete a resource group that still contains resources Terraform doesn't manage.
2. Destroy the Terraform-managed resources:

   ```powershell
   cd terraform
   terraform destroy
   ```

3. Confirm that `budget-cost-<name>` no longer appears under **Cost Management → Budgets** and that the resource group is gone.

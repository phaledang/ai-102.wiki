## Steps:
### 1. First create a log analytics workspace.
### 2. Go to Diagnostic settings -> add diagnostic setting -> click audit, alllogs, allmetrics and choose the workspace created in 1

## Enable diagnostic log collection
Let's start by enabling diagnostic logging using the Azure portal.

 Note

To enable this feature using PowerShell or the Azure CLI, use the instructions provided in [Collect and consume log data from your Azure resources](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/platform-logs-overview).

Navigate to the Azure portal. Then locate and select an Azure AI services resource. For example, your subscription to Speech Services.
Next, from the left-hand navigation menu, locate Monitoring and select Diagnostic settings. This screen contains all previously created diagnostic settings for this resource.
If there is a previously created resource that you'd like to use, you can select it now. Otherwise, select + Add diagnostic setting.
Enter a name for the setting. Then select Archive to a storage account and Send to log Analytics.
When prompted to configure, select the storage account and OMS workspace that you'd like to use to store you diagnostic logs. Note: If you don't have a storage account or OMS workspace, follow the prompts to create one.
Select Audit, RequestResponse, and AllMetrics. Then set the retention period for your diagnostic log data. If a retention policy is set to zero, events for that log category are stored indefinitely.
Select Save.
It can take up to two hours before logging data is available to query and analyze. So don't worry if you don't see anything right away.
### View and export diagnostic data from Azure Storage

Azure Storage is a robust object storage solution that is optimized for storing large amounts of unstructured data. In this section, you'll learn to query your storage account for total transactions over a 30-day timeframe and export the data to excel.

From the Azure portal, locate the Azure Storage resource that you created in the last section.

From the left-hand navigation menu, locate Monitoring and select Metrics.

Use the available drop-downs to configure your query. For this example, let's set the time range to Last 30 days and the metric to Transaction.
When the query is complete, you'll see a visualization of transaction over the last 30 days. To export this data, use the Export to Excel button located at the top of the page.

# Sources
https://learn.microsoft.com/en-us/azure/ai-services/diagnostic-logging
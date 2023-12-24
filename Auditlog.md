View and export diagnostic data from Azure Storage
Azure Storage is a robust object storage solution that is optimized for storing large amounts of unstructured data. In this section, you'll learn to query your storage account for total transactions over a 30-day timeframe and export the data to excel.

From the Azure portal, locate the Azure Storage resource that you created in the last section.
From the left-hand navigation menu, locate Monitoring and select Metrics.
Use the available drop-downs to configure your query. For this example, let's set the time range to Last 30 days and the metric to Transaction.
When the query is complete, you'll see a visualization of transaction over the last 30 days. To export this data, use the Export to Excel button located at the top of the page.

# References
https://learn.microsoft.com/en-us/azure/ai-services/diagnostic-logging
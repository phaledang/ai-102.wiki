##  Identify the breakdown of HTTP responses
AzureDiagnostics
| where TimeGenerated > ago(7d)
| summarize count() by resultSignature_d 
| render barchart

AzureDiagnostics
| where ResourceProvider == "MICROSOFT.COGNITIVESERVICES"

# References
* https://learn.microsoft.com/en-us/azure/search/search-performance-analysis
* https://learn.microsoft.com/en-us/azure/ai-services/diagnostic-logging
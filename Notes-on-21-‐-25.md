### 21. to add more contributors
Use the Access control (IAM) page for the authoring resources in the Azure portal 

https://docs.microsoft.com/en-us/azure/cognitive-services/luis/luis-how-to-collaborate

### 22. to reduce the likelihood that search query requests are throttled.
Solution: You migrate to a Cognitive Search service that uses a higher tier.

https://docs.microsoft.com/en-us/azure/search/search-performance-analysis

### 23. automated call handling system
Text Analytics - detect langue.
Translator - response in their own language.

https://docs.microsoft.com/en-us/azure/cognitive-services/text-analytics/how-tos/text-analytics-how-to-language-detection
 
https://docs.microsoft.com/en-us/azure/cognitive-services/translator/translator-overview

### 24.  Form Recognizer: Azure Cognitive Services Form Recognizer is now Azure AI Document Intelligence.
* https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/quickstarts/get-started-sdks-rest-api?view=doc-intel-4.0.0&pivots=programming-language-csharp
* https://github.com/Azure/azure-sdk-for-net/blob/main/sdk/formrecognizer/Azure.AI.FormRecognizer/samples/README.md
* https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/sdk-overview-v3-1?view=doc-intel-3.1.0&tabs=csharp

### 25 optical character recognition (OCR) and text analytics
https://docs.microsoft.com/en-us/azure/architecture/solution-ideas/articles/cognitive-search-with-skillsets
![image](https://github.com/phaledang/ai-102/assets/22444241/0f46b733-f593-4cbc-b7e0-c321b485aeef)
https://arch-center.azureedge.net/cognitive-search-with-skillsets.vsdx

[Azure Computer Vision](https://azure.microsoft.com/resources/cloud-computing-dictionary/what-is-computer-vision/) uses [text recognition](https://learn.microsoft.com/en-us/azure/cognitive-services/computer-vision/overview-ocr) to extract and recognize text information from images. The [Read API](https://learn.microsoft.com/en-us/azure/cognitive-services/computer-vision/overview-ocr#read-api) uses the latest OCR recognition models, and is optimized for large, text-heavy documents and noisy images.

The [legacy OCR API](https://westus.dev.cognitive.microsoft.com/docs/services/computer-vision-v3-2/operations/56f91f2e778daf14a499f20d) isn't optimized for large documents, but supports more languages. OCR results can vary depending on scan and image quality. The current solution idea uses OCR to produce data in the [hOCR format](https://en.wikipedia.org/wiki/HOCR).
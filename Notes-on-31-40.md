### Projections
Projections are defined in Azure AI Search skillsets, but the end results are the table, object, and image file projections in Azure Storage.
### Types of projections and usage
* Tables:	Azure Table Storage:	Used for data that's best represented as rows and columns, or whenever you need granular representations of your data (for example, as data frames). Table projections allow you to define a schematized shape, using a Shaper skill or use inline shaping to specify columns and rows. You can organize content into multiple tables based on familiar normalization principles. Tables that are in the same group are automatically related.
* Objects:	Azure Blob Storage:	Used when you need the full JSON representation of your data and enrichments in one JSON document. As with table projections, only valid JSON objects can be projected as objects, and shaping can help you do that.
* Files:	Azure Blob Storage:	Used when you need to save normalized, binary image files.

###  reduce the likelihood that search query requests are throttled.
Solution: You add replicas

https://docs.microsoft.com/en-us/azure/search/search-performance-analysis
### Azure search skillset

It seems there might be a slight confusion in your question, as skills-based indexing is not a widely recognized term in the context of Azure Cognitive Search or similar technologies. However, if you are referring to skills in the broader context of Azure Cognitive Search, I can provide information on skillsets.

In Azure Cognitive Search, a skillset is a collection of cognitive skills that are applied to your data during indexing. Cognitive skills are AI components that process the content of your documents to extract information or enrich the content. They can include capabilities such as text extraction, language detection, sentiment analysis, entity recognition, and more.

Here are the basic steps involved in setting up skills-based indexing in Azure Cognitive Search:

Create a Skillset:
Define a skillset that includes the cognitive skills you want to apply to your data. You can create a skillset through the Azure portal, Azure SDKs, or REST APIs.

Define Cognitive Skills:
Within the skillset, specify the cognitive skills you want to use. Cognitive skills are individual processing components that perform tasks like text extraction or image analysis. For example, you might include skills for extracting key phrases, language detection, or entity recognition.

Configure Inputs and Outputs:
For each cognitive skill, configure the input and output fields. Specify where the input data is coming from (e.g., a particular field in your document) and where the output should be stored.

Configure Skillset Execution Order:
If your skillset includes multiple cognitive skills, define the order in which they should be executed. The output of one skill can serve as the input for another.

Attach the Skillset to an Indexer:
When creating or updating an Azure Cognitive Search indexer, attach the skillset to it. This indicates that the defined cognitive skills should be applied during the indexing process.

Run the Indexer:
Start or update the indexer to trigger the skillset execution during the indexing process. The documents in your data source will be processed by the cognitive skills, and the extracted information will be stored in the search index.

By incorporating skillsets into your indexing process, you can enhance the capabilities of Azure Cognitive Search by leveraging AI to extract valuable information from your documents. This can improve search relevance and enable more advanced analysis of your indexed content.

## Face API

https://portal.vision.cognitive.azure.com/gallery/face

https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-identity#face-detection-and-analysis

https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/quickstarts-sdk/identity-client-library

The Azure AI Face service provides AI algorithms that detect, recognize, and analyze human faces in images. Facial recognition software is important in many different scenarios, such as identification, touchless access control, and face blurring for privacy.

You can use the Face service through a client library SDK or by calling the REST API directly. Follow the quickstart to get started.

## Config Azure Cognitive search index
![image](https://github.com/phaledang/ai-102/assets/22444241/afda0c96-94f3-4c5c-a9ec-a785f66fbbae)
* Retrievable: Fields returned in a query response.
* Filterable: Fields that accept a filter expression.
* Sortable: Fields that accept an orderby expression.
* Facetable: Fields used in a faceted navigation structure.
* Searchable: Fields used in full text search. Strings are searchable. Numeric fields and Boolean fields are often marked as not searchable.
* https://learn.microsoft.com/en-us/azure/search/search-get-started-portal
* https://learn.microsoft.com/en-us/azure/search/search-what-is-an-index

## image-analysis
* https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/quickstarts-sdk/image-analysis-client-library-40?tabs=visual-studio%2Clinux&pivots=programming-language-csharp
* https://docs.microsoft.com/en-us/learn/modules/analyze-images-computer-vision/3-analyze-images 
* https://docs.microsoft.com/en-us/azure/cognitive-services/computer-vision/overview-image-analysis

## analyze image
* https://docs.microsoft.com/en-us/learn/modules/analyze-images-computer-vision/3-analyze-images

# References
* https://learn.microsoft.com/en-us/azure/search/knowledge-store-projection-overview








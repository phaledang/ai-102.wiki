# Search performance
* https://docs.microsoft.com/en-us/azure/search/search-performance-analysis

# Private endpoint
* https://docs.microsoft.com/en-us/azure/private-link/private-endpoint-overview

# Direct Line Speech
* [Getting started with Direct Line Speech](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/direct-line-speech#getting-started-with-direct-line-speech)
* [Sample code](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/direct-line-speech#sample-code)
* [Customization](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/direct-line-speech#customization)
* [Reference docs](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/direct-line-speech#reference-docs)
* [Next steps](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/direct-line-speech#next-steps)

Direct Line Speech is a robust, end-to-end solution for creating a flexible, extensible voice assistant. It is powered by the Bot Framework and its Direct Line Speech channel, that is optimized for voice-in, voice-out interaction with bots.

adheres to the Microsoft responsible AI principle of inclusiveness. Inclusiveness: AI systems should empower everyone and engage people.

# translator

https://api.cognitive.microsofttranslator.com/translate?api-version=3.0

curl -X POST "https://api.cognitive.microsofttranslator.com/translate?api-version=3.0&from=en&to=zh-Hans" -H "Ocp-Apim-Subscription-Key: <client-secret>" -H "Content-Type: application/json; charset=UTF-8" -d "[{'Text':'Hello, what is your name?'}]"

### Translate a single input with language autodetection
curl -X POST "https://api.cognitive.microsofttranslator.com/translate?api-version=3.0&to=zh-Hans" -H "Ocp-Apim-Subscription-Key: <client-secret>" -H "Content-Type: application/json; charset=UTF-8" -d "[{'Text':'Hello, what is your name?'}]"

### Translate with transliteration
Let's extend the previous example by adding transliteration. The following request asks for a Chinese translation written in Latin script.

curl -X POST "https://api.cognitive.microsofttranslator.com/translate?api-version=3.0&to=zh-Hans&toScript=Latn" -H "Ocp-Apim-Subscription-Key: <client-secret>" -H "Content-Type: application/json; charset=UTF-8" -d "[{'Text':'Hello, what is your name?'}]"

### Translate to multiple languages
curl -X POST "https://api.cognitive.microsofttranslator.com/translate?api-version=3.0&from=en&to=zh-Hans&to=de" -H "Ocp-Apim-Subscription-Key: <client-secret>" -H "Content-Type: application/json; charset=UTF-8" -d "[{'Text':'Hello, what is your name?'}]"

## Named Entity Recognition
The API returns a list of general named entities in a given document. For the list of supported entity types, check [Supported Entity Types in Text Analytics API](https://aka.ms/taner). See the [Supported languages in Text Analytics API](https://aka.ms/talangs) for the list of enabled languages.

### Request URL
https://{endpoint}/text/analytics/v3.1/entities/recognition/general[?model-version][&showStats][&loggingOptOut][&stringIndexType]

* https://docs.microsoft.com/en-us/azure/cognitive-services/translator/reference/v3-0-translate 
* https://westcentralus.dev.cognitive.microsoft.com/docs/services/TextAnalytics-v3-1/operations/EntitiesRecognitionGeneral
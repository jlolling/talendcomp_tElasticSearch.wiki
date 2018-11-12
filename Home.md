# Talend component tElasticSearchIndexOutput
The purpose is to fill a ElasticSearch index with upsert bulk requests.
The component currently focus on json documents.
The component incoming flow expects 2 columns
* key this is the actual id of the document
* json this is the document to index

To create a json document you can use what ever you want. The easiest way is using the tJSONDoc components ;-)



This is a demonstration job which creates ids and names and fill with it the index.
## First of all create an index:
`PUT http://your_host:9200/test`
Payload to create a mapping named test_type (later referenced as object type).
Refer to the Elastic Search docu: 
https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html

```javascript
{
  "settings": {
    "number_of_shards": 1
  },
  "mappings": {
    "test_type": {
      "properties": {
        "number": {
          "type": "long"
        },
        "name": {
          "type": "text"
        }
      }
    }
  }
}
```
## Now let us create a small demo job to fill this index:
![Demo Job design](https://github.com/jlolling/talendcomp_tElasticsearch/blob/master/doc/tElasticSearchIndexOutput_demo_job_design.png)

### Setup the row generator
We setup 2 columns (number and name) and configure the row generator to use a sequence for the number field and a String random (e.g. using first name).
![Row generator settings](https://github.com/jlolling/talendcomp_tElasticsearch/blob/master/doc/tElasticSearchIndexOutput_demo_job_row_gen_settings.png)
### Setup the json output
The tJSONDocOpen component creates a new empty json object.
The tJSONDocOutput creates fills the current empty json object with the 2 attributes from the flow.
![tJSONDocOutput settings](https://github.com/jlolling/talendcomp_tElasticsearch/blob/master/doc/tElasticSearchIndexOutput_demo_job_jsondoc_settings.png)
### Setup the output for the Elastic Search component
The elastic search component has only 2 fix columns.
We have to provide the values for it. To do that we use a tMap.
![tMap mapping](https://github.com/jlolling/talendcomp_tElasticsearch/blob/master/doc/tElasticSearchIndexOutput_demo_job_tMap_settings.png)
### Setup the tElasticSearchIndexOutput component
This component needs to know: the name of the index, the name of the document type (see mapping) and the hosts.
In the advanced settings you can setup the batch size - used to setup the bulk request size.
![tElasticSearchIndexOutput settings](https://github.com/jlolling/talendcomp_tElasticsearch/blob/master/doc/tElasticSearchIndexOutput_demo_job_basic_settings.png)
Hint: When added to the job, the component has only on the output side columns. Move them with the schema editor to the left side.
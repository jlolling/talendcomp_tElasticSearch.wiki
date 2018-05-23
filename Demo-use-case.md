This is a demonstration job which creates ids and names and fill with it the index.
## First of all create an index:
`PUT http://your_host:9200/test`
```javascript
{
  "settings": {
    "number_of_shards": 1
  },
  "mappings": {
    "test_type": {
      "properties": {
        "key": {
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

### Settings for the row generator

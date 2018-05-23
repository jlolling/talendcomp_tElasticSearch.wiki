This is a demonstration job which creates ids and names and fill with it the index.
First of all create an index:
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
![Camunda workflow with external tasks](https://github.com/jlolling/talendcomp_tCamundaExtTask/blob/master/doc/camunda_workflow.png)
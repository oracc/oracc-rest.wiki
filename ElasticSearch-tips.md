A page listing random tips for running and understanding ElasticSearch.

## Explaining queries

ES has a [`_validate` endpoint](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-validate.html), which checks whether a query is valid or not. It also accepts an `explain` parameter, which, if true, will give a description of what (Lucene?) query is actually being run. This can be very helpful when experimenting with different query types or parameters.

To read the query from a file, use the `--binary-data "@filename"` syntax (`--binary-data` preserves line changes, compared to `--data`). You must also set the `content-type` to JSON, or it will not be understood.

For example, if the file `es_query` contains the query description:

```
{
  "query": {
    "bool": {
        "should": [
            {
                "multi_match": {
                    "query": "cyrus",
                    "fields": ["cf", "gw"],
                    "type": "phrase_prefix"
                }
            },
            {
                "multi_match": {
                    "query": "cylinder",
                    "fields": ["cf", "gw"],
                    "type": "phrase_prefix"
                }
            }
        ]
    }
  }
}
```

then running

```bash
curl "localhost:9200/oracc/_validate/query?explain=true&pretty" -XGET --data-binary "@es_query" -H "Content-Type: application/json"
```

will give:
```
{
  "valid" : true,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "failed" : 0
  },
  "explanations" : [
    {
      "index" : "oracc",
      "valid" : true,
      "explanation" : "(gw:\"cyrus*\" | cf:\"cyrus*\") (gw:\"cylinder*\" | cf:\"cylinder*\")"
    }
  ]
}
```

Further notes:
- The endpoint also accepts the `pretty` parameter so the response can be pretty-printed (as with other endpoints).
- The URL must be quoted because of the `&`! 
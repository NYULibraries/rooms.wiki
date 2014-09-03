Rooms still uses the [Tire](https://github.com/karmi/retire) gem for interfacing with ElasticSearch (ES), which is deprecated and only techincally supports ES <= 0.9. It explicitly does not support ES 1.x.

The cloud-hosted ES we have was previously on 1.0, which supported deprecated syntax which we were using in a filtered query:

```ruby
query do
  string "#{on_day_field}:#{on_day}"
  filtered do
    filter :term, :deleted => false
    filter :term, :is_block => false
    filter :term, :user_id => user_id
  end
end
```

When Bonsai upgraded to 1.3, this syntax was dropped and errors appeared.

`ElasticsearchParseException[Expected field name but got START_OBJECT \"filtered\"]`

These errors were not seen by all users because this particular query is only called on the policy restricting users to one reservation on a day, i.e. non-admins.

The support team over at Bonsai helped me with an alternative syntax:

```json
{
    "query": {
        "filtered": {
            "filter": {
                "and": [
                    { "term": { "deleted": false }},
                    { "term": { "is_block": false }},
                    { "term": { "user_id": 1 }}
                ]
            },
            "query": {
                "query_string": {
                    "query": "created_at_day:2014-09-02"
                }
            }
        }
    },
    "size": 10
}
```

Which translates to Tire DSL as:

```ruby
query do
  filtered do
    filter :term, :deleted => false
    filter :term, :is_block => false
    filter :term, :user_id => user_id
    query do
      string "#{on_day_field}:#{on_day}"
    end
  end
end
```

It's important to keep in mind that [`filtered`](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/query-dsl-filtered-query.html) is the type of query and it can take filters and a query. This is how the support team explained it to me,

Another alternative Bonsai recommended was to use `bool` as opposed to `and` in this case:

```json
{
    "query": {
        "filtered": {
            "filter": {
                "bool": {
                  "must": [
                      { "term": { "deleted":  false }},
                      { "term": { "is_block": false }},
                      { "term": { "user_id":  1 }}
                  ]
                }
            },
            "query": {
                "query_string": {
                    "query": "created_at_day:2014-09-02"
                }
            }
        }
    },
    "size": 10
}
```

Consider this fix to be a patch since the Tire DSL does not support ES. However, because this application is fully tested we can be sure that our current implementation uses syntax that is still supported in ES 1.3.

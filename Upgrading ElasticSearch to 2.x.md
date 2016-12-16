As of December 2016, the application has been updated to be compatible with ElasticSearch 2.x and elasticsearch-rails, no longer ES 1.7 and the [retire](https://github.com/karmi/retire) gem.

## Update model

Change the index settings to the new syntax and optionally use `as_indexed_json` to fully customize how the fields appear:

```
settings index: { number_of_shards: 1 } do
  mappings dynamic: "false" do
    indexes :id, type: "integer"
    indexes :title, type: "string"
    indexes :type_of_room, type: "string"
    indexes :description, type: "string"
    indexes :size_of_room, type: "string"
    indexes :image_link, type: "string"
    indexes :sort_order, type: "integer"
    indexes :sort_size_of_room, type: "integer"
    indexes :room_group, type: "string"
    indexes :opens_at, type: "string"
    indexes :closes_at, type: "string"
  end
end

def as_indexed_json(options={})
  {
    id: id,
    title: title,
    type_of_room: type_of_room,
    description: description,
    size_of_room: size_of_room,
    image_link: image_link,
    sort_order: sort_order,
    sort_size_of_room: sort_size_of_room,
    room_group: room_group.code,
    opens_at: opens_at,
    closes_at: closes_at
  }
end
```

## Update search syntax

### Phrase search

Change the old `string 'my search phrase'` syntax to the following:

```
match '_all' => { query: options[:q], type: :phrase }
```

### Boolean chaining search

In 1.x we were able to use the [`and`](https://www.elastic.co/guide/en/elasticsearch/reference/2.0/query-dsl-and-filter.html) and [`or`](https://www.elastic.co/guide/en/elasticsearch/reference/2.0/query-dsl-or-filter.html) operators to chain filters like this:

```json
{
  "query": {
    "filtered": {
      "filter": {
        "and": [
          { "term": { "deleted": false }},
          { "term": { "is_block": false }},
          { "term": { "user_id": "user_id" }}
        ]
      }
    }
  }
}
```

In 2.x we have to change this to use the new [`bool`](https://www.elastic.co/guide/en/elasticsearch/reference/5.x/query-dsl-bool-query.html) query to get the same result:

```
{
  query: {
    constant_score: {
      filter: {
        bool: {
          must: [
            { term: { deleted: false } },
            { term: { is_block: false } },
            { term: { user_id: "user_id" } }
          ]
        }
      }
    }
  }
}
```

## Using the ElasticSearch-DSL Ruby gem

If you're using the elasticsearch-dsl in Ruby instead of using a hash or raw json, you'll need to include the module and wrap  the query in `Elasticsearch::DSL::Search.search`:

```
include Elasticsearch::DSL
...
query = Elasticsearch::DSL::Search.search do
  query do
    terms room_group: room_group_filter, execution: "or"
  end
  # Default sort by room group and then default
  if resort
    sort do
      by options[:sort], { order: options[:direction] }
    end
  else
    sort do
      by :room_group, { order: :asc }
      by options[:sort], { order: options[:direction] }
    end
  end
  search_size = options[:per].to_i
  from (page -1) * search_size
  size search_size
end
results = Room.search(query)
```

## Pagination

For pagination, use Kaminari like this:

```
results = Room.search(query).page(page)
```

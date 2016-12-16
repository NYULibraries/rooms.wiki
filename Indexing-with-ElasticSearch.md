## Rooms search with ElasticSearch (ES)

The rooms search uses indexed searching courtesy of [ElasticSearch](http://www.elasticsearch.org/) with the gem ~~[tire](https://github.com/karmi/tire)~~ [elasticsearch-rails](https://github.com/elastic/elasticsearch-rails) which exposes the [ElasticSearch DSL](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl.html) to integrate easily with ActiveRecord.

### Install ElasticSearch

If you are locally hosting ES or setting it up for development, download [the latest distribution](https://www.elastic.co/downloads/elasticsearch).

Or install with homebrew:

	brew search elasticsearch
	brew install elasticsearch@2.4

**Version Note** 12/16/16 - Upgraded to ElasticSearch 2.4.

### Start up ElasticSearch for development

To start it up locally run the following command `elasticsearch`. Alternatively you can start it up with a custom config file:

	elasticsearch -D es.config=config/elasticsearch.yml

You can find ElasticSearch by visiting:

	http://localhost:9200/

#### Initialization Failed

If you get this you may have a corrupt index. Be careful with this but you may need to delete the entire index and recreate it with:

```
rm -rf /usr/local/var/elasticsearch
```

### ElasticSearch on Rails

[elasticsearch-rails](https://github.com/elastic/elasticsearch-rails) is a gem which exposes the ElasticSearch DSL to a Ruby environment. We can easily integrate ES into our existing models and utilize the included rake tasks for quick index creation and import.

### Index records in ElasticSearch

Elasticsearch-rails comes with the following rake commands with which you can index your models from your database into your ES environment:

	RAILS_ENV=staging bundle exec rake environment elasticsearch:import:model CLASS='Room' FORCE=true
	RAILS_ENV=staging bundle exec rake environment elasticsearch:import:model CLASS='Reservation' FORCE=true

### Environment-specific ElasticSearch indexes

The default index name uses the model name. If you want to maintain environment based indexes add the following to your `Reservation` model:

	index_name { "#{Rails.env}_reservations" }

This will create environment-specific indexes like:

	http://{BONSAI_URL}/staging_reservations

### Testing with ElasticSearch

#### Creating a test index

Use the, frankly amazing, [elasticsearch-extensions](https://github.com/elastic/elasticsearch-ruby/tree/master/elasticsearch-extensions) gem to launch elasticsearch instances only for your test suite:

```
# Gemfile
group :test do
	gem 'elasticsearch-extensions'
end

# spec/rails_helper.rb OR spec/spec_helper.rb
ES_CLASSES = [Room, Reservation]
config.before :suite do
	Elasticsearch::Extensions::Test::Cluster.start(port: 9200) unless Elasticsearch::Extensions::Test::Cluster.running?
	ES_CLASSES.each do |esc|
		esc.__elasticsearch__.create_index! force: true
	end
end

config.after :suite  do
	ES_CLASSES.each do |esc|
	 esc.__elasticsearch__.client.indices.delete index: esc.index_name
	end
	Elasticsearch::Extensions::Test::Cluster.stop(port: 9200)
end
```

### Bonsai: Cloud-hosted ElasticSearch

In a development environment we can use a locally installed ES instance and access it at `http://localhost:9200/test_reservations`. However, when moving into a production capacity it's important to ensure that the data is quickly retrievable with as little downtime as is possible and frequent backups. So...cloud.

[Bonsai](http://www.bonsai.io/) is a cloud-hosted ES service which functions as an add-on through [Heroku](http://www.heroku.com).

The rooms application has implemented Bonsai in production.

#### Performance benchmarking

We ran the following benchmark command to load up the availability grid on a full production database:

    bundle exec rails benchmarker --runs 10 'get "/reservations/new", :reservation => { :which_date => 1.day.from_now.strftime("%Y/%m/%d"), :hour => "1", :minute => "00", :ampm => "pm", :how_long => 180 }'

Before the implementation of ElasticSearch it yielded the results below. This loads up all rooms and reservations entirely from mysql.

    BenchmarkerTest#test_get_reservations_new_reservation_which_date_1_day_from_now_strftime_y_m_d_hour_1_minute_00_ampm_pm_how_long_180 (9.16 sec warmup)
         wall_time: 8.70 sec
            memory: unsupported
           objects: unsupported
           gc_runs: 11
           gc_time: -130 ms

After the implementation of ElasticSearch, but before the implementation of cloud-hosted Bonsai, it yielded these results:

    BenchmarkerTest#test_get_reservations_new_reservation_which_date_1_day_from_now_strftime_y_m_d_hour_1_minute_00_ampm_pm_how_long_180 (1.21 sec warmup)
         wall_time: 434 ms
            memory: unsupported
           objects: unsupported
           gc_runs: 2
           gc_time: -40 ms

After implementation of Bonsai cloud-hosted ElasticSearch:

    BenchmarkerTest#test_get_reservations_new_reservation_which_date_1_day_from_now_strftime_y_m_d_hour_1_minute_00_ampm_pm_how_long_180 (878 ms warmup)
         wall_time: 197 ms
            memory: unsupported
           objects: unsupported
           gc_runs: 0
           gc_time: -40 ms

We ran the benchmarks in intervals of 10, 100 and 1000 runs with only an increase of 20-40 ms. Caching was ignored. Also note the drastic decrease in garbage collection.

##### That's a 97.74% decrease in time spent on the most expensive action in the application.

To make meanings of these metrics see the readme from rails-perftest: [https://github.com/rails/rails-perftest#metrics](https://github.com/rails/rails-perftest#metrics)

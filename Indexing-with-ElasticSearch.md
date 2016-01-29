## Rooms search with ElasticSearch (ES)

The rooms search uses indexed searching courtesy of [ElasticSearch](http://www.elasticsearch.org/) with the gem [tire](https://github.com/karmi/tire) which exposes the ElasticSearch DSL to integrate easily with ActiveRecord.

### Install ElasticSearch

If you are locally hosting ES or setting it up for development, download [the latest distribution](http://www.elasticsearch.org/guide/reference/setup/installation/).

Or install the last 1.7.x from homebrew on a Mac:

	brew install elasticsearch17

Currently works with 1.7.2 on Bonsai and 1.7.4 on Travis.

**Note** You will need to install Java 1.7 or later to run it.

### Start up ElasticSearch for development

To start it up locally run the following command `bin/elasticsearch`. Alternatively you can start it up with a custom config file:

	sudo elasticsearch

You can find ElasticSearch by visiting:

	http://localhost:9200/

#### Initialization Failed

If you get this you may have a corrupt index. Be careful with this but you may need to delete the entire index and recreate it with:

```
rm -rf /usr/local/var/elasticsearch
```

### ElasticSearch on Travis

To ensure that tests continue to work on travis for our specific version of ElasticSearch add the following to your `.travis.yml`:

```
before_script:
  - curl -0 https://download.elastic.co/elasticsearch/elasticsearch/elasticsearch-1.7.4.deb && sudo dpkg -i --force-confnew elasticsearch-1.7.4.deb
  - sudo service elasticsearch start
	- sleep 10
```

### ElasticSearch on Rails

[Tire](https://github.com/karmi/tire) is a gem which exposes the ElasticSearch DSL to a Ruby environment. We can easily integrate ES into our existing models and utilize the included rake tasks for quick index creation and import.

**Update** Tire has been _retired_ (ha-ha) and doesn't support ES 1.x. This project should be updated to use [elasticsearch-rails](https://github.com/elasticsearch/elasticsearch-rails), the recommended way to interface with ES in Rails.

### Index records in ElasticSearch

Tire comes with the following rake commands with which you can index your models into your tire environment:

	bundle exec rake environment tire:import CLASS=Room FORCE=true
	bundle exec rake environment tire:import CLASS=Reservation FORCE=true

### Environment-specific ElasticSearch indexes

Add this to your Tire model:

	index_name("#{Rails.env}_reservations")

This will create environment-specific indexes like:

	http://{BONSAI_URL}/staging_reservations

### Testing with ElasticSearch

#### Creating a test index

The above environment-specific index won't work in the test environment without a minor tweak.

When using WebMock and VCR in test environment you cannot make physical web requests so when trying to run a tire import with the `RAILS_ENV=test` variable the Rails environment is loaded up but WebMock requires you to stub loading the ES model and spits out an error. A workaround for this was to add the following code to an initializer:

	if Rails.env.test?
	  WebMock.allow_net_connect!
	end

Then run the import commands with a `RAILS_ENV` specified:

	RAILS_ENV=staging bundle exec rake environment tire:import CLASS=Reservation FORCE=true

#### Running tests

Every call to ES is an HTTP call so obviously you'll need to implement VCR or something similar when testing.

Not-obviously, tire makes a call to ES when it loads the environment so in your test helper wrap the line that loads the Rails environment up in a VCR cassette:

	VCR.use_cassette('load elasticsearch models') do
	  require File.expand_path('../../config/environment', __FILE__)
	end

### Bonsai: Cloud-hosted ElasticSearch

In a development environment we can use a locally installed ES instance and access it at `http://localhost:9200/test_reservations`. However, when moving into a production capacity it's important to ensure that the data is quickly retrievable with as little downtime as is possible and frequent backups. So, without utilizing any Microsoft products but just stealing a phrase, to the cloud!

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

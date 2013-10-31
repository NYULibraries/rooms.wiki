## Rooms search with ElasticSearch (ES)

The rooms search uses indexed searching courtesy of [ElasticSearch](http://www.elasticsearch.org/) with the gem [tire](https://github.com/karmi/tire) which exposes the ElasticSearch DSL to integrate easily with ActiveRecord.

### Install ElasticSearch

If you are locally hosting ES or setting it up for development, download [the latest distribution](http://www.elasticsearch.org/guide/reference/setup/installation/).

Or install it from homebrew on a Mac:

	brew install elasticsearch

### Start up ElasticSearch for development

To start it up locally run the following command `bin/elasticsearch` or `bin/elasticsearch -f` to run it in the fore-ground. Alternatively you can start it up with a custom config file:

	sudo elasticsearch -f -D es.config=/usr/local/opt/elasticsearch/config/elasticsearch.yml

You can find ElasticSearch by visiting:

	http://localhost:9200/

### ElasticSearch on Rails

[Tire](https://github.com/karmi/tire) is a gem which exposes the ElasticSearch DSL to a Ruby environment. We can easily integrate ES into our existing models and utilize the included rake tasks for quick index creation and import.

#### Alternative Ruby Gems

[Flex](https://github.com/ddnexus/flex) is another gem that exposes the ElasticSearch DSL, but is newer than tire and doesn't have as large a user community.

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
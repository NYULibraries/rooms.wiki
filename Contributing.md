So you want to contribute code to FindingAids? Awesome!
We encourage the following for getting enhancements/fixed incorporated into FindingAids.

1. Browse the source
2. Report bugs on GitHub Issues
3. Fork the repo and submit a pull request on GitHub, bonus points for increasing the testing coverage

## Testing 
[We]((https://coveralls.io/r/NYULibraries/rooms)
[love](https://coveralls.io/r/NYULibraries/nyulibraries_assets)
[tests](https://coveralls.io/r/NYULibraries/authpds-nyu).
[Seriously](https://coveralls.io/r/NYULibraries/nyulibraries_deploy).
Please make sure you have tests to accompany your code changes.
A pull request with just a failing test is lovely.  
A pull request with just code changes and no tests is whatever the opposite of lovely is.
Tests are in [`test`](/NYULibraries/rooms/blob/master/test).
For testing framework, we use the [default Rails mechanisms](http://guides.rubyonrails.org/testing.html).
For deterministic HTTP testing we use [VCR](/vcr/vcr).

## Environments
Just a development environment currently.

## Deploy
We use Jenkins and capistrano to deploy our code, so once your pull request has been merged, the changes will be
pushed automatically to the appropriate environment. For quick deployment we have a set of [shared deployment scripts](https://github.com/NYULibraries/nyulibraries_deploy).

## Components
There are many different parts to Rooms, which means plenty of opportunities to contribute to improving the application.
The main components are detailed below.

### UI
This being a rails application, UI components are in [`app/views`](/NYULibraries/rooms/blob/master/app/views) 
and [`app/assets`](/NYULibraries/rooms/blob/master/app/assets).  At the NYU Division of Libraries we have a 
[shared set of layouts and assets](/NYULibraries/nyulibraries_assets) that we leverage across applications so 
you may want to start there.

Keep in mind we use [Twitter's Bootstrap](http://twitter.github.io/bootstrap/) front-end framework to, well, bootstrap
our UI.

### Searching
We use the [Tire](https://github.com/karmi/tire) gem to search an [ElasticSearch](http://www.elasticsearch.org/) index hosted on [Heroku](http://www..heroku.com) with [Bonsai](http://www.bonsai.io/). Phew!

### Login
We use a custom extension of [Authlogic](/binarylogic/authlogic) for [PDS](/scotdalton/authpds) at [NYU](/scotdalton/authpds-nyu).

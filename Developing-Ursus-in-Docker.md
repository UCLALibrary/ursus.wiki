# Prerequisites

# Getting started

```
git clone git@github.com:UCLALibrary/ursus.git
cd ursus
docker-compose run web bundle exec rake db:setup
docker-compose up
```

Ursus should now be running on [port 3003](http://localhost:3003).

The data you're viewing is coming from a solr instance, preloaded with data from [Californica-test](https://californica-test.library.ucla.edu), and should not need to be changed in most cases, since ursus is a discovery interface only. You can see the solr console on [port 8983](http://localhost:8983).


#### Running the Test Suite

1. Make sure are in the root tab 
1. Make sure mysql is running
1. Run `bundle exec rspec spec`
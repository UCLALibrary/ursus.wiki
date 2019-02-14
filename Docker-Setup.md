# UCLA Library Management - Ursus

<img align="left" width="150" src="http://digital2.library.ucla.edu/imageResize.do?contentFileId=78999&scaleFactor=0.4">

---

#### Ursus is designed as the public interface for UCLA's digital library content.

[Bruin Bear (statue)](http://digital2.library.ucla.edu/viewItem.do?ark=21198/zz0009b6bm)
In 1984 to mark its 50th Anniversary, the UCLA Alumni Association commissioned "Mighty Bruins" and presented the Bruin Bear Statue to the university. The [statue](http://www.publicartinla.com/UCLAArt/bruin_bear.html) is now a campus landmark and a focal point in Westwood Plaza.

---

[![Build Status](https://travis-ci.org/UCLALibrary/ursus.svg?branch=master)](https://travis-ci.org/UCLALibrary/ursus)
[![Apache 2.0 License](http://img.shields.io/badge/APACHE2-license-blue.svg)](./LICENSE)
[![Coverage Status](https://coveralls.io/repos/github/UCLALibrary/ursus/badge.svg?branch=ci%2Fadd-coveralls)](https://coveralls.io/github/UCLALibrary/ursus?branch=ci%2Fadd-coveralls)

--- 

### Development Environment Initial Setup with Docker

First, clone the repo from GitHub:

    git clone git@github.com:UCLALibrary Ursus.git
    cd Ursus

After that, you can run `docker-compose` to bring up the development environment:

    docker-compose up

The first time you create the environment, you'll also need to provision the databases.  
From within the  Ursus` directory, run:

    docker-compose run web bash
    bundle exec rake db:setup
    bundle exec rake Ursus:ingest:ladnn_sample

If this succeeds without error, you've successfully created your Ursus environment and loaded some sample records.

To access some of the services that you'll need, try finding them at the following locations:

- Ursus -> http://localhost:3000/
- Fedora -> http://localhost:8080/fcrepo/rest
- Solr -> http://localhost:8983/solr/#/

#### Running the Test Suite

1. Make sure are in the root tab 
1. Make sure mysql is running
1. Run `bundle exec rspec spec`
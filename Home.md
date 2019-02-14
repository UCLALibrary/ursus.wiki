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

    git clone git@github.com:UCLALibrary/californica.git
    cd californica

After that, you can run `docker-compose` to bring up the development environment:

    docker-compose up

The first time you create the environment, you'll also need to provision the databases.  
From within the `californica` directory, run:

    docker-compose run web bash
    bundle exec rake db:setup
    bundle exec rake californica:ingest:ladnn_sample

If this succeeds without error, you've successfully created your Californica environment and loaded some sample records.

To access some of the services that you'll need, try finding them at the following locations:

- Californica -> http://localhost:3000/
- Fedora -> http://localhost:8080/fcrepo/rest
- Solr -> http://localhost:8983/solr/#/

#### Running the Test Suite

1. Make sure are in the root solr from your Californica `test` environment is running.
1. Make sure mysql is running
1. Run `rspec spec`

---

### Development Environment Initial Setup (non-Docker)

#### Prerequisites
Requirements:
1. Ruby and Bundler
1. MySQL (or MariaDB), Node.js, and Java
1. Various build tools (Ubuntu packages are listed below - not sure about other
   distros...)

1. Install MySQL (or MariaDB)
1. Ensure that Java, Rails > 5, and Ruby > 2.2 are installed
1. Run `bundle install`
1. Create an `ursus` database user, `urus_development` and `ursus_test` database and grant that user
   all permissions to the ursus databases.
1. Run `rails db:migrate`
1. To configure your `development` and `test` environments, create files called `.env.development` and `.env.test`.  You can use the `dotenv.sample` file as an example for which environment variables you need to set.
1. Make sure the `config/blacklight.yml` points to the solr index from your Californica environment. (This should be handled by the environment variables in the `.env.*` files)

#### Running Development Environment

1. Make sure the solr from your Californica `development` environment is running.
1. Make sure mysql is running
1. Run `rails s -p 3001`.  (If you are running both Californica and Ursus at the same time, they can't both use Rails default port 3000, so you'll have to change one of them.)
1. Visit `http://localhost:3001` in your browser (or whatever host and port you have configured for Rails)

#### Running the Test Suite

1. Make sure the solr from your Californica `test` environment is running.
1. Make sure mysql is running
1. Run `rspec spec`


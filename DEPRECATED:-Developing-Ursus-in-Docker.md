> [!WARNING]
> **Deprecated documentation**
>
> This page is retained for historical reference and may no longer describe
> the current Ursus application or development environment.
>
> For current documentation, start with [[Solr in Ursus]].

# Prerequisites
+ [Docker](https://docs.docker.com/install) 
+ [Docker Compose](https://docs.docker.com/compose/install/)  

# Getting started

$ `git clone git@github.com:UCLALibrary/ursus.git`  
$ `cd ursus`  
$ `docker-compose run web bundle exec rails db:setup`  
$ `docker-compose up`  

Ursus should now be running on [port 3003](http://localhost:3003).

The data you're viewing is coming from a solr instance, preloaded with data from [Californica-test](https://californica-test.library.ucla.edu), and should not need to be changed in most cases, since ursus is a discovery interface only. You can see the solr console on [port 8983](http://localhost:8983).


#### Running the Test Suite

1. Connect to a shell *inside* the container with `docker-compose run web bash`
1. Run `bundle exec rspec spec`


#### Where everything comes from.

The primary docker-compose.yml uses a clone of ursus-test's (??? dev? stage? prod?) solr index. This enables you to run a local instance of ursus while using our test servers to obtain IIIF manifests and image tiles.

Unfortunately the solr index has to be manually obtained from our backups and checked in to the [UCLALibrary/docker-solr-ursus](https://github.com/UCLALibrary/docker-solr-ursus) repo, which will trigger a build of [uclalibrary/solr-ursus](https://cloud.docker.com/u/uclalibrary/repository/docker/uclalibrary/solr-ursus) on dockerhub.

---

# Running against a local version of Californica

Sometime you will need to develop in an environment where Ursus and Californica are sharing the same Solr data.

In Ursus the standard developer environment comes pre-populated with data from [Californica-test](https://californica-test.library.ucla.edu). 

In order to use other data, you will need to run our management app Californica alongside Ursus. The file `docker-compose-with-californica.yml` is set up to allow this.

---

1. Get your Californica environment running
[Follow the Californica instructions to get a local instance of Californica running on `port 3000`](https://github.com/UCLALibrary/californica#getting-started)

2. Get your Ursus environment running
    + Spin up your environment and start the app:
        + `docker-compose -f docker-compose-with-californica.yml up`

    + Run the database migration
        + `docker-compose -f docker-compose-with-californica.yml run web bundle exec rake db:setup`

    **Note:** If you get a database error make sure that you are running californica as outlined above (1. Get your Californica environment running)
    ```
    Mysql2::Error::ConnectionError
    Unknown MySQL server host 'db' (-2)
    ```
3. You will have to explicitly specify the alternate `docker-compose` file **every time** you run a `docker-compose` command  
    For example:   
    + Open a shell inside a container  
        `docker-compose -f docker-compose-with-californica.yml run web bash`
    + Run the test suite  
        `docker-compose -f docker-compose-with-californica.yml run web bundle exec rspec spec`

# Running `byebug` to debug code
### To debug code running under the development web server container
  1. add a `byebug` call in the code you want to debug
  1. restart the web container by running `docker-compose restart web`
  1. run docker ps and get the <ID> of the ursus/web container.
  1. run `docker attach <ID>` and press enter. You'll be able to access the byebug prompt.

### To open a debug prompt within the test suite
  1. add a `byebug` call in the code you want to debug
  1. run your test suite in the way you normally do

# Running rails commands natively

It is possible to run rails natively against backing services running in docker. Personally, [I](https://github.com/andrewbenedictwallace/) run the rails server in docker but like to run tests and rake commands natively. This has the side benefit of maintaining a copy of Ursus' various dependency libraries in a place where a text editor can find them (they're not very good at digging through docker containers).

[I](https://github.com/andrewbenedictwallace/) haven't worked out consistent instructions for doing this yet, however. Here's a rough outline:

1. Install the proper version of ruby with rvm, rbenv, or similar.
1. Change `config/solr.yml` and `config/blacklight.yml` to point to `http://localhost:8983/solr/calursus` by default.
1. Point `config/database.yml` to `http://127.0.0.1:3306` by default. It's important to *not* use `localhost` here, because that would make the mysql client try to connect via a socket, which doesn't work with docker.
1. Run `bundle install`
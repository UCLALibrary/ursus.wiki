# Development Environment Setup with Docker

<img align="left" width="150" src="http://digital2.library.ucla.edu/imageResize.do?contentFileId=78999&scaleFactor=0.4">

---

#### Ursus is designed as the public interface for UCLA's digital library content.

[Bruin Bear (statue)](http://digital2.library.ucla.edu/viewItem.do?ark=21198/zz0009b6bm)
In 1984 to mark its 50th Anniversary, the UCLA Alumni Association commissioned "Mighty Bruins" and presented the Bruin Bear Statue to the university. The [statue](http://www.publicartinla.com/UCLAArt/bruin_bear.html) is now a campus landmark and a focal point in Westwood Plaza.

---

## Follow these steps

### Clone the repo from GitHub

$ `git clone git@github.com:UCLALibrary/ursus.git`
$ `cd ursus`

### Bring up the development environment
ursus$ `docker-compose up`

### Provision the databases
The first time you create the environment, you'll also need to provision the databases.  
From within the Ursus directory, run:

ursus$ `docker-compose run web bash`  
root@7db9b4cef76b:/ursus$ `bundle exec rake db:setup`  
root@7db9b4cef76b:/ursus$ `bundle exec rake Ursus:ingest:ladnn_sample`

Run all your Rails commands from this 

If this succeeds without error, you've successfully created your Ursus environment and loaded some sample records.

To access some of the services that you'll need, try finding them at the following locations:

- Ursus -> http://localhost:3000/
- Fedora -> http://localhost:8080/fcrepo/rest
- Solr -> http://localhost:8983/solr/#/

#### Running the Test Suite

1. Make sure are in the root tab 
1. Make sure mysql is running
1. Run `bundle exec rspec spec`
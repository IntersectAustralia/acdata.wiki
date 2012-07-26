This document gives an overview of the system for future developers including those who may wish to reuse the application and/or contribute changes.

# Setting Up Your Local Environment
## Set up for Rails development
If you haven't already, you will need to set up your computer for Rails development. We highly recommend Mac or Linux over Windows as a development environment.

Install RVM (see https://rvm.io/rvm/install/ for the latest - steps below may change over time)
```
curl -L get.rvm.io | bash -s stable
source ~/.rvm/scripts/rvm
```
Find the requirements (and follow the instructions):
```
rvm requirements
```
Install Ruby 1.9.3
```
rvm install ruby-1.9.3-p194
```
Install PostgreSQL (Centos)
```
sudo yum install postgresql84 postgresql84-server
sudo /etc/init.d/postgresql start
```
Install PostgreSQL (Mac)

We recommend using [Homebrew](http://mxcl.github.com/homebrew/) 
```
brew install postgresql
```
Local Package Setup
```
Install gd, libffi, openldap, ImageMagick
```
then follow the instructions it provides

You'll also need to set up OpenLDAP. See [[Setting up OpenLDAP]] for more information.

## Set up ACData
Create a gemset in RVM
```
rvm use ruby-1.9.3-p194@acdata --create
```
Install bundler
```
gem install bundler
```
Clone your fork of the repository
```
git clone git@github.com:[your github username]/acdata.git
cd acdata# accept .rvmrc
```
Install required gems
```
bundle install
```
Setup your PostgreSQL user
```
sudo su - postgres
createuser -P acdata
$ => Enter password for new role: acdata
$ => Enter it again: acdata
Shall the new role be a superuser? (y/n) n
Shall the new role be allowed to create databases? (y/n) y
Shall the new role be allowed to create more new roles? (y/n) n

createdb acdata-dev
createdb acdata-test
```
Create database schema, run seed and populate scripts (creates test data in local dev environment)
```
rake db:setup
rake db:seed db:populate
```

Update the deploy config.
This file should be located in `/data/acdata_deploy_config.yml`
```
eln_url:  
eln_uid:
nmr: # provide details of the NMR FTP server
  ftp_host:
  ftp_user:
  ftp_password:
  download_dir: # the local folder where NMR folders from the FTP server will be copied to
aperio_mock: true
aperio:
  base_url:
  project_list_url: # The url should link to the page that lists the projects along with their ACData IDs
  export_data_url: # The url should link to where you can export CSVs for the Project table
  slide_thumbnail_url: # The url should provide the parameters that gives the slide thumbnail from the Aperio imageserver
  label_thumbnail_url: # The url should provide the parameters that gives the label thumbnail from the Aperio imageserver
  username: # the account will hold all the slide datasets that are synced between ACData and the Aperio server
  password:
  instrument_name: 
  slide_file_type:
  label_file_type:
  dataserver: # details of the Aperio data server for syncing projects from ACData to the Aperio server
    url:
    port:

```

Start up a local server, then have a look around at http://localhost:3000
```
rails s
```

# Key Components
* Ruby on Rails application (the application has been tested on Apache with Passenger (mod_rails), but can be run on your preferred deployment stack).
* PostgreSQL database (other databases can be supported).
* File system (when batch files are uploaded, they are stored on the file system prior to being processed)

# Navigating The Code
ACData is a Ruby on Rails (3.0) application so it follows the standard Rails application layout. Refer to the official Rails guides if you need an explanation of the directory layout.
Some key libraries we use are:
* Devise (authentication)
* Cancan (authorisation)
* JQuery
* Prawn (PDF generation)
* Paperclip (file upload)
* Whenever (Cron tool)

Refer to the Gemfile for a more complete list

Refer to the [[Domain Model]] for an overview of the database tables/domain concepts involved.

# Automated Tests
ACData has a full suite of RSpec and Cucumber tests. RSpec is used to unit test our code. Cucumber is used for acceptance testing. We elected not to write RSpec tests for views or controllers as these are very well covered by the Cucumber features. 

Some of the libraries we use for testing are:
* RSpec
* Cucumber with Capybara
* Factory girl
* Email spec

# Guide For Contributing
We welcome any contributions to the code base. Please send us a pull request with your changes. Any changes should have accompanying RSpec examples and Cucumber features, and the full test suite should be passing.
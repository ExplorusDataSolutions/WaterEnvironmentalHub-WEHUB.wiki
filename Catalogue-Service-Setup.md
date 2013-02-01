You can find the Catalogue Service in [/services/catalogue/](https://github.com/tesera/WEHub/tree/master/services/catalogue). The Catalogue Service runs on Ruby 1.9.2-p180 and Rails 3.0.3. This app depends on the GeoServer and the GeoNetwork application in addition to PostGIS and GDAL. The Catalogue Service will not work properly until all those dependencies are running.

## To Install the Catalogue Service

### Install dependencies
* Use the Linux distributions package manager (yum, apt-get) to install GDAL
* [[Postgres, Compile and Install Postgres From Source]] to increase the default column and table name lengths
* Use the Linux distributions package manager (yum, apt-get) to install PostGIS and it's associated utilities
* Install [nginx](Nginx: Setup, Compile, and Install from Source)

### Install procedures

##### app setup

1. from apps dir clone repo from github : `` git clone https://github.com/tesera/WEHub.git ``
2. install rvm if not installed : https://rvm.io/rvm/install/ ``  \curl -L https://get.rvm.io | bash -s stable ``
3. install ruby 1.9.2 via rvm : `` rvm install 1.9.2 ``
4. switch to ruby 1.9.2 ruby : `` rvm use 1.9.2 ``
5. create gemset for app : `` rvm gemset create wecat-rails303 `` (has to be named same as .rvmrc file)
6. cd into catalog app root dir : `` cd WEHub/services/catalogue `` (should ask you to trust the .rvmrc -> yes)
7. install rails : `` gem install rails -v 3.0.3 ``
8. run bundler : `` bundler install ``

** .rvmrc note: rvm will switch to the proper gemset because the init.d.script cd's into the app directory and triggers the .rvmrc. If at one point the app startup changes this might have to be revisited.

##### db setup
* Run rake db:create
* Run rake db:migrate
* Run rake db:fixtures:load
* [Spatially enable the _catalogue_development_ database](Postgres, Spatially Enable a Postgres Database)

##### other settings and app startup
* Modify the IP addresses of the dependencies if needed in the /config/environments/ directory
* Start Rails _rails server -p 3000 --debugger_ to test that our dependencies are resolved, then visit the running site. 
* Stop the server
* Start the server using boot.sh to start the production environment

## Additional Environment Info

_/config/environments/production.rb_ dependency configuration example

> config.geoserver_address = 'http://184.73.111.158:8080'   

> config.enginey_address = 'http://localhost:3002'

> config.geonetwork_address = 'http://localhost:9090'

> config.catalogue_address = 'http://localhost:3000'

_rvm list_

> rvm rubies

> => ruby-1.9.2-p180 [ x86_64 ]

>    ruby-1.8.7-p334 [ x86_64 ]

_gem list --local_

> abstract (1.0.0)

> actionmailer (3.0.3)

> actionpack (3.0.3)

> activemodel (3.0.3)

> activerecord (3.0.3)

> activeresource (3.0.3)

> activesupport (3.0.3)

> akami (1.2.0)

> ar_fixtures (0.0.4)

> archive-tar-minitar (0.5.2)

> arel (2.0.10, 2.0.7)

> builder (2.1.2)

> bundler (1.1.3)

> choice (0.1.6)

> columnize (0.3.6, 0.3.2)

> dalli (2.0.5, 1.1.2)

> dbf (1.7.5)

> diff-lcs (1.1.2)

> erubis (2.6.6)

> exception_notification (2.4.1)

> factory_girl (1.3.3)

> factory_girl_rails (1.0.1)

> faraday (0.8.0)

> google-spreadsheet-ruby (0.1.8)

> gyoku (0.4.6)

> hashie (1.2.0, 1.0.0)

> hoe (2.9.1)

> httpauth (0.1)

> httpi (1.1.1)

> i18n (0.6.0, 0.5.0)

> kgio (2.6.0)

> linecache19 (0.5.12)

> log4r (1.1.10)

> mail (2.2.19, 2.2.14)

> mime-types (1.18, 1.16)

> multi_json (1.3.5)

> multipart-post (1.1.5)

> nokogiri (1.5.2, 1.4.4)

> nori (1.1.3)

> oauth (0.4.6)

> oauth2 (0.6.1)

> pg (0.10.1)

> polyglot (0.3.3, 0.3.1)

> rack (1.2.1)

> rack-mount (0.6.14, 0.6.13)

> rack-test (0.5.7)

> rails (3.0.3)

> railties (3.0.3)

> raindrops (0.7.0)

> rake (0.8.7)

> rgeo (0.3.7)

> rgeo-geojson (0.2.3)

> rgeo-shapefile (0.2.3)

> roo (1.10.1, 1.9.3)

> rspec (2.4.0)

> rspec-core (2.4.0)

> rspec-expectations (2.4.0)

> rspec-mocks (2.4.0)

> rspec-rails (2.4.1)

> ruby-debug-base19 (0.11.25)

> ruby-debug19 (0.11.6)

> ruby-ole (1.2.11.3, 1.2.11.1)

> ruby_core_source (0.1.5)

> rubyzip (0.9.8, 0.9.4)

> savon (1.1.0)

> spreadsheet (0.7.1, 0.6.5.4)

> thor (0.14.6)

> todonotes (0.1.0)

> treetop (1.4.10, 1.4.9)

> tzinfo (0.3.33, 0.3.23)

> unicorn (4.1.1)

> uuidtools (2.1.2)

> wasabi (2.5.0)

> will_paginate (3.0.2)
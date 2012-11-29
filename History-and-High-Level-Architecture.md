The WEHub was developed under stringent constraints both in time and resources. Decisions were made based on these constraints to ensure success. The following is a brief commentary on some of our notable decisions. We decided to use open source applications and projects over in-house applications. While this decision worked out for the most part, projects like EngineY became a burden as we discovered some of its code was incomplete. We outsourced our UI and HTML templates; this let us quickly get the UI up and running, but also left us with significant technical debt as the HTML templates were marginal (below current HTML/CSS design techniques).

## High Level Architectural Diagram
This high level diagram shows the dependencies within the system. Looking at this diagram we can see that the Website has a dependency on the Social Network. We can also see that the Website is dependent on almost everything. It's important to note that the dependency between the Website and GeoServer is minimal, we're using GeoServer and its out of the box caching to display shape files via Open Layers. The Catalogue Service and GeoServer have a stronger dependency where the Catalogue Service is depending on data and format translations from GeoServer.  ![test](https://github.com/tesera/WEHub/blob/master/wiki/images/Highlevel.jpg?raw=true) 

## Open source applications
### GeoNetwork
GeoNetwork acts as our search index, it provides free text search, date range search, and bounding box search capabilities. GeoNetwork is a fairly heavy weight and clunky application, but it's functionality meet our needs. The Open Source [Elasticsearch](http://www.elasticsearch.com/) application was also evaluated, however its lack of geographic search capabilities and the effort required to implement these features kept us from using it.

### GeoServer
GeoServer holds our base data layer - base data is maintained internally by the Tesera team. GeoServer offered a user friendly interface to maintain and add new datasets. Going forward the base data could be moved into the Catalogue service alongside our User submitted data. However on our first iterations the WEHub did not allow users to edit datasets upon submission and GeoServer allowed the Tesera team to manage data out of the box.

### Nginx and Unicorns
Nginx is our reverse proxy and Unicorn is our HTTP server for our Rails bases apps and services. EngineY is a Rails 2 app and does not make use of these applications.

## Open source projects
### EngineY
EngineY provides user authentication, password management, maintains user profiles, and maintains group memberships. EngineY has a number of detractors: it uses an older version of Ruby and Rails, some features are incomplete or buggy (group membership), and there's a fair amount of cruft in the code. Going forward I would recommend evaluating alternative projects. EngineY is based on Rails 2 and runs on the Thin web server.

## In House Applications
### Search App
The Search App is the website. It's based on Rails 3 and Ruby. The Search App connects into GeoNetwork, EngineY, the Catalogue Service and does not have a database.

### Catalogue Service
The Catalogue Service contains most of the application data - GeoServer contains all our Base Data. User submitted datasets and information regarding external services are stored in the Catalogue Service, along with user reviews, recently viewed datasets, and favourite dataset lists. This service is based on Rails 3 and Ruby, but has no HTML views. It would have been nice to have user reviews, recently viewed, and favourite lists in a separate service, but pragmatism, time constraints and the cost of maintaining another service dictated otherwise. The Catalogue Service connects into GeoServer (retrieving data for downloads) and manages translations (CSV, JSON, XML). The Catalogue Service connects to a PostGIS database and makes use of some of PostGIS executables and GDAL executables. Various console scripts run through cronjobs touch on the Catalogue Service.

### Consoles and Cronjobs
A number of console scripts have been created to manage the WEHub. Some of these scripts have been single use scripts while others are run on a schedule via cronjobs. 
### Scheduled Scripts
* catalogue/kill_pgsql2shp.sh - pgsql2shp is a PostGIS utility triggered from the catalogue service when translating a shape file. This script kills any hung up instances of pgsql20shp daily.
* catalogue/do_import_geocens.sh - GeoCens is an organization that provides some of our external services. This script pings GeoCens then updates the Catalogue Service daily.
* catalogue/do_import_alberta_water_portal.sh - The Alberta Water Portal is an organization that provides some of our external services. This script pings The Alberta Water Portal then updates the Catalogue Service daily.
* catalogue/do_import_water_cloud.sh - The Water Cloud is an organization that provides some of our external services. This script pings the Water Cloud then updates the Catalogue Service daily.
* geonetwork/do_recycle_tomcat_and_email.sh - GeoNetwork is a big Java application that runs on the Tomcat webservice, GeoNetwork can consume a large amount of memory (possibly a memory leak), recycling Tomcat daily is a quick way to free up memory.
* geonetwork/do_import.sh - This script loads GeoNetwork's search index with the latest data from the Catalogue Service daily.
* geoserver/do_import.sh - This script loads the base data from GeoServer into the Catalogue Service daily.
* search/do_clear_search_cache_and_email.sh - This script clears the memory cache for the Search App daily.
* search/do_clear_html_cache_and_email.sh - This script clears the HTML cache for the Search App weekly.
* search/do_prime_search_and_email.sh - This script primes the Search App cache after the cache has been purged.
* consoles/catalogue/do_refresh_geoserver_cache.sh - This script caches some of the large datasets from GeoServer in the Catalogue Service to make downloads quicker.
* consoles/geonetwork/do_reboot_tomcat_when_offline_and_email.sh - This script monitors GeoNetwork's Tomcat and restarts it when crashes.
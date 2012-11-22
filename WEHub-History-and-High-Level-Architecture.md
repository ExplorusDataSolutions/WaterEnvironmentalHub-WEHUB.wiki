The WEHub was developed under stringent constraints both in time and resources. In order to make use of available resources and meet delivery schedules a number of open source applications and projects were used.

## Open source applications
### GeoNetwork
GeoNetwork acts as our search index, it provides free text search, date range search, and bounding box search capabilities. GeoNetwork is a fairly heavy weight and clunky application, but it's functionality meet our needs. The Open Source [Elasticsearch](http://www.elasticsearch.com/) application was also evaluated, however its lack of geographic search capabilities and the effort required to implement these features kept us from using it.

### GeoServer
GeoServer holds our base data layer - base data is maintained internally by the Tesera team. GeoServer offered a user friendly interface to maintain and add new datasets. Going forward the base data could be moved into the Catalogue service alongside our User submitted data. However on our first iterations the WEHub did not allow users to edit datasets upon submission and GeoServer provided those capabilities out of the box.

### Nginx and Unicorns
Nginx is our reverse proxy and Unicorn is our HTTP server for our Rails bases apps and services.

## Open source projects
### EngineY
EngineY provides user authentication, password management, maintains user profiles, and maintains group memberships. EngineY has a number of detractors: it uses an older version of Ruby and Rails, some features are incomplete or buggy (group membership), and there's a fair amount of cruft in the code. Going forward I would recommend evaluating alternative projects.

## In House Applications
### Search App
The Search App is the website. It's based on Rails 3 and Ruby. The Search App connects into GeoNetwork, EngineY, the Catalogue Service and does not have a database.

### Catalogue Service
The Catalogue Service contains most of the application data aside from GeoServer which contains all our Base Data. User submitted datasets and information regarding external services are stored in the Catalogue Service, along with user reviews, recently viewed datasets, and favourite dataset lists. This service is based on Rails 3 and Ruby, but has no HTML views. It would have been nice to have user reviews, recently viewed, and favourite lists in a separate service, but pragmatism, time constraints and the cost of maintaining another service dictated otherwise. The Catalogue Service connects into GeoServer (retrieving data for downloads) and manages translations (CSV, JSON, XML). Various console scripts run through cronjobs touch on the Catalogue Service.

### Consoles




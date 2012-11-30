### Managing apps through Init.d
On our production machine you can start, stop, or restart our applications through the init.d scripts. To start the catalogue service you would run _/etc/init.d/wehub-catalogue start_. Similarly to start nginx you would run _/etc/init.d/nginx start_ or to start geoserver you would run _/etc/init.d/geoserver start_.

### Managing Unicorn (our web server)
To stop unicorn, log onto the production machine then run _kill --QUIT `cat tmp/pids/unicorn.pid`_ while in the Rails app root (e.g. /projects/WEHub/services/catalogue or /projects/WEHub/apps/search). To start unicorn run the boot.sh script in the respective directory.

### Connecting to Postgres
Log onto the production machine and run _psql -U catalogue -c catalogue_development_

### Updating Git
Run a _git pull_ request.

### Caching
The catalogue service and search app make use of HTML file caching, page caching, controller caching, and memcached. The HTML cache is located in /projects/WEHub/apps/search/public. You can discover the other cache locations in the config files.


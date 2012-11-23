1. Install PostgreSQl and PostGIS
2. Run _createlang plpgsql yourdatabase_
3. Run _psql -d yourdatabase -f **postgis.sql**_
4. Run _psql -d yourdatabase -f **spatial_ref_sys.sql**_

The SQL files referenced above can generally be found in the contrib directory. On our development machine they live in _/usr/share/postgresql/8.4/contrib/postgis-1.5/_
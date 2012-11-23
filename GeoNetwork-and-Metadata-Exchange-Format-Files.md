Geonetwork uses Metadata Exchange Format (MEF) files to import data into its Search Index. The WEHub uses a cron job (/geonetwork/do_import.rb) to update the Search Index daily, this cron jog creates MEF files and pushes them to GeoNetwork daily.

MEF files are actually zip files. 

There are 3 types of MEF content: 

1. simple : both public and private are omitted.
2. partial : only public files are provided.
3. full : both public and private files are provided.

The full spec can be found here: [[Metadata Exchange Format v1.1|http://geonetwork-opensource.org/stable/developers/mef/index.html]]
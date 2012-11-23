Setup GeoNetwork using the instructions outlined on their [website](http://www.geonetwork-opensource.org/manuals/trunk/users/quickstartguide/installing/index.html).

GeoNetwork has been modified for the WEHub, once GeoNetwork is installed and running, copy our [dependencies](https://github.com/tesera/WEHub/tree/master/dependencies/geonetwork) into the respective directory. 

WEHub modifications of GeoNetwork include:

1. Extension of the MEF upload schema and search result schema to pass along additional metadata in the form of JSON
1. A bug fix which prevented search results from being searchable by date range
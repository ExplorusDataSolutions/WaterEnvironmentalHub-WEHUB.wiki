`<html xmlns="http://www.w3.org/1999/xhtml">
<head>
  <script src="http://maps.google.com/maps?file=api&amp;v=2&amp;key=ABQIAAAAjpkAC9ePGem0lIq5XcMiuhR_wWLPFku8Ix9i2SXYRVK3e45q1BQUd_beF8dtzKET_EteAjPdGDwqpQ" type="text/javascript"></script>
  <script src="http://www.openlayers.org/api/OpenLayers.js"></script>
  <script src="http://clients.multimap.com/API/maps/1.1/metacarta_04"></script>

  <h1>WEHub Basedata Test</h1>

  <div style="width:80%; height:80%" id="map"></div>

  <script defer="defer" type="text/javascript">

    var map;
    var long = "-114.801";
    var lat = "53.295";
    var zoom = 6;

    function init(){

	map = new OpenLayers.Map('map');

	//Add map controls
	map.addControl(new OpenLayers.Control.PanZoomBar());
    map.addControl(new OpenLayers.Control.MouseToolbar());
    map.addControl(new OpenLayers.Control.MousePosition());
    map.addControl(new OpenLayers.Control.Permalink());
    map.addControl(new OpenLayers.Control.ScaleLine());



	//Add layer switcher



    //Declare base layers
    //var google = new OpenLayers.Layer.Google("Google Maps");
    //var googles = new OpenLayers.Layer.Google("Google Satellite", { 'type': G_SATELLITE_MAP });
    //var googleh = new OpenLayers.Layer.Google("Google Hybrid", { 'type': G_HYBRID_MAP });
	var WMS = new OpenLayers.Layer.WMS( "WEHUB WMS",
                    "http://174.129.10.37:8080/geoserver/wms?service=WMS&version=1.1.0&request=GetMap&layers=WE_HUB", {layers: 'basic'});

	//Add layers to map
    map.addLayer(WMS);


    var layer_switcher = new OpenLayers.Control.LayerSwitcher();
    //map.addControl(layer_switcher);

	map.setCenter(new OpenLayers.LonLat(long, lat), zoom);
	//if (!map.getCenter()) map.zoomToMaxExtent();

	};



  </script>
</head>
<body onload = "init()">
  <p>Displaying Basedata from the WEHub Geoserver Published Data</p>
</body>`
[[[[PageOutline]](2)]]

##. New features and enhancements

###. New features

####. MapFish Client

* Widgets migrated from Dojo to Ext
* Feature list widget ("example":http://demo.mapfish.org/stable/examples/edition/list.html)
* Box searcher
* Control toolbar ("example":http://demo.mapfish.org/stable/examples/map/toolbar.html)

####. MapFish Server Framework

* MapFish project code generation (see [[HowToUseMapFishServer]])

####. MapFish Server Library

* Java implementation of GeoJSON writer

###. Enhancements

* Complete rework or the GeoStat widgets and core components. Among other things: (1) to improve reusability functionalities have been moved from the widgets to the core components, (2) to simplify code the GeoStat core components now rely on "OpenLayers Styles Framework":http://trac.openlayers.org/wiki/Styles.

For further details, see the "enhancement ticket list":https://trac.mapfish.org/trac/mapfish/query?milestone=0.2+Release&type=enhancement&order=priority.

##. Bugs

See the "defect ticket list":https://trac.mapfish.org/trac/mapfish/query?milestone=0.2+Release&type=defect&order=priority.

##. API changes

* g[[MfLocation]] must now be set to mfbase/mapfish (instead of mfbase)
* path to compressed MapFish.js file is now mfbase/release/mapfish/MapFish.js (it was mfbase/release/MapFish.js)

mapfish.widgets.geostat.Choropleth and mapfish.widgets.geostat.proportionalSymbol
 
* geo[[StatUrl]] property renamed url

[[[[PageOutline]](2)]]

##. New features & enhancements

###. New features

Main new features:

1. Server-side
# Rails
  * Rails plugin #279 [1311]
# Print Module (Java)
  * vector layers (OpenLayers.Layer.Vector) #197 [1249]
  * multiple PDF layers #255 [1246]
# Web Framework (Python) 
  * MapFish Protocol order_by parameter #249 [1221]
1. Client-side
* Context menus in the layer tree #275 [1256]
* Print action (to create toolbar buttons for printing) #300 [[1344](1343])
* Feature store #308 [1360]
* Recenter on coordinates widget #248 [1333]
* A Google Earth/MapFish integration "example":http://demo.mapfish.org/mapfishsample/1.1/examples/earth/earth.html

For a complete list, see the "enhancement ticket list":https://trac.mapfish.org/trac/mapfish/query?milestone=1.1+Release&type=enhancement&order=priority.

##. Bugs

Main fixed bugs:

# Server-side
  1. Print Module (Java)
   * The image legends may not be printed #281
   * JSON spec may not be fully read #326 [1375]
  1. Web Framework (Python)
   * the bbox filter isn't 100% correct #191 [1325]
   * limit or maxfeatures parameters are not sent to SQL request #325 [1378]

For a complete list, see the "defect ticket list":https://trac.mapfish.org/trac/mapfish/query?milestone=1.1+Release&type=defect&order=priority.

##. API changes

None.
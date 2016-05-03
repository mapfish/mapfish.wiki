##. Mapfish-Source-Code for print-testing


The code should lay in ......mapfish/client/examples/map/



<!DOCTYPE html>
<html>
<head>
  <title>Gastronomap</title>
    <link rel="stylesheet" type="text/css" href="../../mfbase/ext/resources/css/ext-all.css" />

<link rel="stylesheet" type="text/css" href="../../mfbase/mapfish/mapfish.css"/>
    <!--  <script type="text/javascript" src="../../mfbase/openlayers/lib/Firebug/firebug.js"></script>-->
    <script type="text/javascript" src="../../mfbase/openlayers/lib/OpenLayers.js"></script>

    <script type="text/javascript" src="../../mfbase/ext/adapter/ext/ext-base.js"></script>
   <script type="text/javascript" src="../../mfbase/ext/ext-all-debug.js"></script>

    <script type="text/javascript">
      // Because of a bug in Firefox 2 we need to specify the [[MapFish]] base path.
      // See https://bugzilla.mozilla.org/show_bug.cgi?id=351282
      var g[[MfLocation]] = "../../mfbase/mapfish/";
    </script>

    <script type="text/javascript" src="../../mfbase/mapfish/MapFish.js"></script>
    <script type="text/javascript" src="../examples.js"></script>
    
 	<style type="text/css">
	html, body {
        font: normal 12px verdana;
        margin: 0;
        padding: 0;
        border: 0 none;
        overflow: hidden;
             height: 100%;
    
    }
    </style>
	<script type="text/javascript">



    Ext.BLANK_IMAGE_URL = '../../mfbase/ext/resources/images/default/s.gif';
  
    Ext.onReady(function() {

//  var lon=8.081621899;
//  var lat=52.32397829;
  
       var zoom = 16;

        map = new [[OpenLayers]].Map('center',{num[[ZoomLevels]]: 18});
 var wms = new [[OpenLayers]].Layer.WMS("OSM", 
"http://osm.wheregroup.com/cgi-bin/mapserv?map=/data/umn/osm/osm_basic.map", {layers: 'OSM_Basic'},{singleTile:true});
            
            
            
            
 map.addLayers([wms]);
 map.addControl(new [[OpenLayers]].Control.Navigation());
         map.addControl(new [[OpenLayers]].Control.[[PanZoomBar]]());    
         map.addControl(new [[OpenLayers]].Control.[[MousePosition]]());
       
         
   var print[[ConfigUrl]] = mapfish.SERVER_BASE_URL + 'info.json';          
     var toolbar = new mapfish.widgets.toolbar.Toolbar({
        map: map,
        configurable: false,
        items: [new mapfish.widgets.print.[[PrintAction]]({
            map: map,
            configUrl: print[[ConfigUrl]],
            fillSpec: function(printCommand) {
                mapfish.widgets.print.[[PrintAction]].prototype.fillSpec.call(this, printCommand);

          
                printCommand.spec.comment = "No comment";
                printCommand.spec.mapTitle = "PrintControl";
            }
        })]
    });
        

   var lon=8.04715579964279;
  var lat=52.2713647994337;


    map.setCenter(new [[OpenLayers]].[[LonLat]](lon,lat),zoom);

 var mapcomponent = new mapfish.widgets.[[MapComponent]]({map: map});
       
        var viewport = new Ext.Viewport({
            layout:'border',
            items:[
                new Ext.[[BoxComponent]](
               { 
                    region: 'north',
                    el: 'north',
                    height:60
                }
                
                
                ),{
                    region: 'south',
                    contentEl: 'south',
                    split: true,
                    height: 6,
                    minSize: 100,
                    maxSize: 200,
                    collapsible: false,
                    margins: '0 0 0 0'
                },
                
                {
                    region: 'west',
                    id: 'west-panel',
                    title: 'West',
                    split: true,
                    width: 200,
                       minSize: 175,
                    maxSize: 400,
                    collapsible: true,
                    margins: '0 0 0 5',
                    layout: 'accordion',
                    layoutConfig:{
                       animate: true
                    }
                    ,
                    items: [{
              contentEl: 'help',
              collapsed: false,
              title: 'Help',
              autoScroll: true,
              bodyStyle: 'padding: 7px;',
              border: false
            },]
                },{
                    region: 'center',
                    title: 'Map',
                    layout: 'fit',
                    tbar: toolbar,
 items: mapcomponent
                }
               ,{
                    region: 'east',
                          id: 'east-panel',
                           split: true,
                    title: '',
                    width: 1,
                    height:1,
                    minSize: 1,
                    maxSize: 1,
                    collapsible: false,
                    margins: '0 0 0 5',
                } 
             ]
        });
    });
    

	</script>
</head>
<body>
  <div id="north">
  </div>
  <div id="center">
 
  </div>
  <div id="south">
    <p></p>
  </div>
  
  <div id='help'>
  help
  </div>

 </body>
</html>




[[BR]]
[[BR]]

The file proxy2.cgi should be in your cgi-bin-directory 
(might be /etc/apache2/cgi-bin/), it looks like:
[[BR]]
[[BR]]






#!/usr/bin/env python 


"""This is a blind proxy that we use to get around browser
restrictions that prevent the Javascript from loading pages not on the
same server as the Javascript.  This has several problems: it's less
efficient, it might break some sites, and it's a security risk because
people can use this proxy to browse the web and possibly do bad stuff
with it.  It only loads pages via http and https, but it can load any
content type. It supports GET and POST requests."""

import urllib2
import cgi
import sys, os

# Designed to prevent Open Proxy type stuff.

allowedHosts = ['www.openlayers.org', 'openlayers.org', 
                'labs.metacarta.com', 'world.freemap.in', 
                'www.bsc-eoc.org','www.your_server.de','www.your_server.de:8080',
                'sigma.openplans.org','osm.wheregroup.com',
                'www.openstreetmap.org','demo.mapfish.org','www.camptocamp.org']

method = os.environ["REQUEST_METHOD"]

if method == "POST":
    qs = os.environ["QUERY_STRING"]
    d = cgi.parse_qs(qs)
    if d.has_key("url"):
        url = d["url"][0]
    else:
        url = "http://www.openlayers.org"
else:
    fs = cgi.[[FieldStorage]]()
    url = fs.getvalue('url', "http://www.openlayers.org")

try:
    host = url.split("/")[2]
    if allowedHosts and not host in allowedHosts:
        print "Status: 502 Bad Gateway!!!"
        print "Content-Type: text/plain"
        print
        print "This proxy does not allow you to access that location (%s)." % (host,)
        print
        print os.environ
  
    elif url.startswith("http://") or url.startswith("https://"):
    
        if method == "POST":
            length = int(os.environ["CONTENT_LENGTH"])
            headers = {"Content-Type": os.environ["CONTENT_TYPE"]}
            body = sys.stdin.read(length)
            r = urllib2.Request(url, body, headers)
            y = urllib2.urlopen(r)
        else:
            y = urllib2.urlopen(url)
        
        # print content type header
        i = y.info()
        if i.has_key("Content-Type"):
            print "Content-Type: %s" % (i["Content-Type"])
        else:
            print "Content-Type: text/plain"
        print
        
        print y.read()
        
        y.close()
    else:
        print "Content-Type: text/plain"
        print
        print "Illegal request."

except Exception, E:
    print "Status: 500 Unexpected Error"
    print "Content-Type: text/plain"
    print 
    print "Some unexpected error occurred. Error text was:", E




In your Apache-configuration-file you will need an entry like


    [[ScriptAlias]] /cgi-bin/ /etc/apache2/cgi-bin/
        <Directory "/etc/apache2/cgi-bin">
                [[AllowOverride]] None
                Options +ExecCGI -[[MultiViews]] +[[SymLinksIfOwnerMatch]]
                Order allow,deny
                Allow from all
        </Directory>



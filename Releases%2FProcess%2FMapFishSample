= Release Process for !MapFish sample [DRAFT] =
[[PageOutline(2)]]

The pages lists the steps that must be achieved for releasing a new version of !MapFish sample ({{{/sample}}} in the SVN). A release of the sample application is done each time a release for !MapFish server is done.

== SVN branch ==

 * create a branch of mapfish/sample/trunk/ and name it x.y (x and y are the major and minor release num, respectively)
{{{
svn copy http://www.mapfish.org/svn/mapfish/sample/trunk/ http://www.mapfish.org/svn/mapfish/sample/branches/x.y
}}}
 * check out the branch
{{{
svn co http://www.mapfish.org/svn/mapfish/sample/branches/x.y
}}}
 * edit {{{setup.py}}} to adjust "version" and "install_requires", the version must be the same as the {{{mapfish}}} package
 * commit the changes to {{{setup.py}}} in the branch
 * '''outdated''' in {{{mapfishsample/demos}}} update the URLs of !MapFish's wms and tilecache to x.y
 * '''outdated''' commit the changes in the branch

== Update demo server ==

'''Warning''' The following is '''outdated'''. Read !MapFishSample's README.txt file to know how to build and deploy !MapFishSample.

----
The steps described here can be conducted by c2c people only. This is documented here to avoid spreading out documentation.

 * checkout https://project.camptocamp.com/svn/c2c_mapfish/mapfishsample/trunk 
{{{
svn co https://project.camptocamp.com/svn/c2c_mapfish/mapfishsample/trunk 
}}}
 * change dir to {{{config}}} and create a new config file:
{{{
c2cpc33.camptocamp.com-var-www-demo.mapfish.org-private-mapfish-demo_MapFish_vx.y-mapfishsample
}}}
 * in this config file adjust {{{VERSION}}} and {{{DB_VERSION}}}
 * commit the new config file
 * create a branch of the {{{mapfishsample}}} deploy-compliant wrapper
{{{
svn cp https://project.camptocamp.com/svn/c2c_mapfish/mapfishsample/trunk https://project.camptocamp.com/svn/c2c_mapfish/mapfishsample/branches/x.y
}}}
 * checkout the new branch
 * change dir to {{{x.y}}} and change the {{{mapfishsample}}} svn:externals from {{{mapfish/sample/trunk}}} to {{{mapfish/sample/branches/x.y}}}
{{{
cd x.y
svn pe svn:externals .
}}}
 * change dir to {{{MapFish}}} and change the {{{client}}} svn:externals from {{{mapfish/framework/client/trunk}}} to {{{mapfish/framework/branches/x.y}}}:
{{{
cd MapFish
svn pe svn:externals .
}}}
 * change dir to {{{server}}} and change the {{{python}}} svn:externals from {{{mapfish/framework/server/trunk}}} to {{{mapfish/framework/server/branches/x.y}}}:
{{{
cd server
svn pe svn:externals .
}}}
 * commit the changes
 * edit {{{deploy/deploy-mapfishsample.sh}}}
  * change {{{PROJECT_SVN_BASE}}}
  * add {{{MAPFISH_PKG_INDEX}}}
{{{
MAPFISH_PKG_INDEX="http://${MAPFISH_PKG_HOST}/downloads/x.y/pkg"
}}}

 * log into the demo server as admin
 * update the data dir
{{{
cd /var/www/demo.mapfish.org/private/mapfish/data
svn --username elemoine --no-auth-cache up
}}}
 * edit {{{create_database.bash}}} and change {{{DBNAME}}}
 * change user to postgres and run {{{create_database.bash}}}
{{{
cd /var/www/demo.mapfish.org/private/mapfish/data
./create_database.bash -p
}}}
 * Run the deploy script
{{{
cd /var/www/demo.mapfish.org/private/mapfish/
mkdir demo_MapFish_vx.y
cd demo_MapFish_vx.y
svn --username elemoine --no-auth-cache co -N https://project.camptocamp.com/svn/c2c_mapfish/mapfishsample/branches/x.y/deploy/ .
chmod u+x deploy-mapfishsample.sh
./deploy-mapfishsample.sh -i
}}}
 * Set permissions
{{{
cd /var/www/demo.mapfish.org/private/mapfish/
chgrp -R www-data demo_MapFish_vx.y
chmod -R 2775 demo_MapFish_vx.y
}}}
 * Modify demo_MapFish_vx.y/mapfishsample/MapFish/client/examples/examples.js:
{{{
    // Some examples, like geostat and search, use XMLHttpRequest's. If those
    // XMLHttpRequest's target a different domain that the serving the page,
    // some proxy is needed. So do not set ProxyHost (and comment this line) if
    // the example pages are served by the same domain than that responding to
    // the XMLHttpRequest's. Otherwise set up a proxy script (for example using
    // the provided proxy.cgi script) and adjust the OpenLayers.ProxyHost
    // variable accordingly.
    //OpenLayers.ProxyHost = "/cgi-bin/proxy.cgi?url=";

    // Define a constant with the base url to the MapFish web service. If you
    // want to rely on the MapFish services provided on demo.mapfish.org/1.0,
    // leave this variable untouched; otherwise modify it appropriately. You
    // may want to use ''.
    //mapfish.SERVER_BASE_URL = 'http://demo.mapfish.org/mapfishsample/1.0/';
    mapfish.SERVER_BASE_URL = '../../';
}}}
 * Modify demo_MapFish_vx.y/mapfishsample/MapFish/client/examples/print/basic.html and simple.html:
{{{
    var printConfigUrl = '../../print/pdf/info.json';
}}}
 * edit {{{/var/www/demo.mapfish.org/conf/demo.conf}}} and change the {{{Stable demo}}} section
 * reload Apache
----

== SVN tag ==

 * create a tag of sample/branches/x.y and name it x.y
{{{
svn copy http://www.mapfish.org/svn/mapfish/sample/branches/x.y http://www.mapfish.org/svn/mapfish/sample/tags/x.y
}}}

== Archive ==

 * export the tag
{{{
$ svn export http://www.mapfish.org/svn/mapfish/sample/tags/x.y mapfish-sample-x.y
}}}
 * create the archive
{{{
$ tar cvzf mapfish-sample-x.y.tar.gz mapfish-sample-x.y
}}}
 * upload
{{{
$ scp mapfish-sample-x.y.tar.gz admin@www.mapfish.org:/var/www/www.mapfish.org/htdocs/downloads/
}}}

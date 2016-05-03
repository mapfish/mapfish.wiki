= DEPRECATED: THIS PAGE CONTAINS OLD CONTENT =

= !MapFish Release Process =
[[PageOutline(2)]]

The pages lists the steps that must be achieved for releasing a new version of !MapFish.

== Deployment ==

 * add a new deploy config file in {{{mapfishsample/configs}}}
{{{
mapfish-www.int.lsn.camptocamp.com-var-www-demo.mapfish.org-private-mapfish-demo_MapFish_vx.y-mapfishsample
}}}

== SVN branch ==

 * create a branch of mapfish/trunk and name it x.y (x and y are the major and minor release num, respectively)
{{{
svn copy http://www.mapfish.org/svn/mapfish/trunk http://www.mapfish.org/svn/mapfish/branches/x.y
}}}
 * check out the branch
{{{
svn co http://www.mapfish.org/svn/mapfish/branches/x.y/mapfishsample
}}}
 * change svn:externals property of !MapFish/mfbase to appropriate !OpenLayers release tag
{{{
svn propedit svn:externals MapFish/client/mfbase
}}}
 * change svn:externals property of mapfishsample to appropriate !MapFish and !MapFishSample branches
{{{
svn propedit svn:externals mapfishsample
}}}
 * commit the above, and check out a fresh copy
{{{
svn co http://www.mapfish.org/svn/mapfish/branches/x.y/mapfishsample
}}}
 * in {{{MapFish/client/examples}}}, {{{MapFish/client/mfbase/mapfish/tests}}} and {{{mapfishsample/mapfishsample/public/demos}}} make sure the URLs to Camptocamp's wms and !TileCache are correct
 * in {{{MapFish/server/python/setup.py}}}:
  * add {{{psycopg2}}} to the dependency list
  * fix the revision numbers of dependencies
 * change the version number in the pom.xml files, and remove -SNAPSHOT
 * in {{{mapfishsample/deploy/deploy-mapfishsample.sh}}}
  * change DEPLOY_SVN
  * change PROJECT_SVN_BASE
 * in {{{mapfishsample/mapfishsample/MapFish/deploy/deploy.sh}}}, adjust {{{MAPFISH_PKG_INDEX}}}


== SVN tag ==

 * create a tag of mapfish/branches/x.y and name it x.y
{{{
svn copy http://www.mapfish.org/svn/mapfish/branches/x.y http://www.mapfish.org/svn/mapfish/tags/x.y
}}}
 * change svn:externals property of mapfishsample to appropriate !MapFish and !MapFishSample tags
{{{
svn propedit svn:externals mapfishsample
}}}
 * in {{{mapfishsample/deploy/deploy-mapfishsample.sh}}}
  * change DEPLOY_SVN
  * change PROJECT_SVN_BASE

== Python Package Index ==

(c2c-only)

 * log into dev.camptocamp.com
 * create a new Python Package Index directory in /var/www/dev.camptocamp.com/htdocs/packages/mapfish/
{{{
cd /var/www/dev.camptocamp.com/htdocs/packages/mapfish/
mkdir x.y
}}}
 * add dependency packages in the x.y directory
 * create the index
{{{
python2.4 ../makeindex.py *
}}}

== Demo server ==

(c2c-only)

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
svn --username elemoine --no-auth-cache co -N http://www.mapfish.org/svn/mapfish/branches/x.y/mapfishsample/deploy/ .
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

== Create and publish python package ==

We used to create eggs and make them available in http://dev.camptocamp.com/packages/eggs/.

Old instructions:

 * set the version number to x.y in source:/trunk/MapFish/server/python/setup.py 
 * build !MapFish Python eggs for python 2.4 and 2.5. Instructions [source:/trunk/MapFish/server/python/README here]
 * make them available on http://dev.camptocamp.com/packages/eggs/

We no longer use binary packages, and we use our own Package Index. New instructions:

 * create the package
{{{
cd /tmp
svn export http://www.mapfish.org/svn/mapfish/tags/x.y/MapFish/server/python mapfish-x.y
tar cvzf mapfish-x.y.tar.gz mapfish-x.y
scp mapfish-1.1.tar.gz dev.camptocamp.com:/var/www/dev.camptocamp.com/htdocs/packages/mapfish/x.y
}}}
 * recreate the package index (see above) so that the mapfish package is included

== Archives ==

 * Log on the server. Replace x.y below by the branch name:
 {{{
 cd /var/www/demo.mapfish.org/private/mapfish/scripts
 ./make_archives.sh /var/www/www.mapfish.org/htdocs/downloads/ x.y
 }}}
 * This will make the archives visible on
  * http://www.mapfish.org/downloads/MapFish-x.y.tar.gz
  * http://www.mapfish.org/downloads/MapFishSample-x.y.tar.gz
 * Test that the archive content is correct (maybe adjust the script).

== Update Maven site ==

 * Log into www.mapfish.org
{{{
cd /var/www/demo.mapfish.org/private/mapfish/demo_MapFish_vx.y/mapfishsample/MapFish/server/java
./updateWeb.sh
}}}

== Release page ==

 * Create the Releases/x.y wiki page based on the template given on the [wiki:Releases] page

== API doc ==

 * Log on www.mapfish.org as www-data
{{{
/var/www/www.mapfish.org/private/mapfish/scripts
./make_apidoc.sh /var/www/www.mapfish.org/htdocs/apidoc/ x.y
}}}

== Data dumps ==

 * The c2corg, geostat and editing dumps must be available on the web

== SVN trunk ==

 * change the URLs to Camptocamp !TileCache and WMS
 * change the version number in the pom.xml files, and remove -SNAPSHOT
= Release Process for !MapFish server =
[[PageOutline(2)]]

The pages lists the steps that must be achieved for releasing a new version of !MapFish server ({{{/framework/server}}} in the SVN).

== SVN branch ==

 * create a branch of mapfish/framework/server/trunk/ and name it x.y (x and y are the major and minor release num, respectively)
{{{
svn copy http://www.mapfish.org/svn/mapfish/framework/server/trunk/ http://www.mapfish.org/svn/mapfish/framework/server/branches/x.y
}}}
 * check out the branch
{{{
http://www.mapfish.org/svn/mapfish/framework/server/branches/x.y
}}}
 * edit {{{setup.py}}} to set the revision number of !MapFish to x.y (look up every occurrence of the old revision number!), and to fix the revision number of its dependencies, then commit your changes
{{{
vim setup.py
svn ci -m "set the revision number of MapFish to x.y, and fix the revision number of its dependencies"
}}}
 * edit {{{docs/index.txt}}}, {{{docs/installation.txt}}}, and {{{docs/conf.py}}} and use the correct version number for {{{version}}}, {{{release}}}, and {{{go-mapfish-framework-x.y.py}}}

== SVN tag ==

 * create a tag of mapfish/framework/server/branches/x.y and name it x.y
{{{
svn copy http://www.mapfish.org/svn/mapfish/framework/server/branches/x.y http://www.mapfish.org/svn/mapfish/framework/server/tags/x.y
}}}

== Python Package Index ==

 * log into www.mapfish.org as user {{{admin}}}
{{{
ssh admin@www.mapfish.org
}}}
 * create a new Python Package Index directory in {{{/var/www/www.mapfish.org/htdocs/downloads/}}}
{{{
cd /var/www/www.mapfish.org/htdocs/downloads/
mkdir x.y
}}}
 * build packages
  * for Linux we need binary packages for Shapely, psycopg2 and simplejson
  * for Windows we need binary packages for simplejson only (the go script relies on .exe for Shapely and psycopg2)
  * one can use {{{easy_install -zmaxd dir}}} to get binary packages
  * and {{{pip install -r requirements.txt --download-dir=dir --no-install}}} to source packages (with requirements.txt being created with {{{pip freeze}}})
 * upload packages
  * packages are uploaded into {{{admin@www.mapfish.org:/var/www/www.mapfish.org/htdocs/downloads/x.y/}}}
 * create the index
{{{
$ ssh admin@www.mapfish.org
$ cd /var/www/www.mapfish.org/htdocs/downloads/x.y/
$ rm -fr pkg/
$ python ../makeindex.py *
}}}
 * also push mapfish release x.y to our development pypi ({{{all}}})
{{{
$ cp mapfish-x.y-py* /var/www/www.mapfish.org/htdocs/downloads/all/
$ cd /var/www/www.mapfish.org/htdocs/downloads/all/
$ rm -fr pkg/
$ python2.4 ../makeindex.py *
$ exit
}}}
 * register and upload to Pypi, follow http://docs.python.org/distutils/packageindex.html
{{{
$ cd server
$ python setup.py register
$ python setup.py sdist --formats=gztar,zip upload
}}}

== Go script ==

 * checkout the tag
{{{
http://www.mapfish.org/svn/mapfish/framework/server/tags/x.y
}}}
 * generate go-mapfish-framework-x.y.py script
{{{
cd x.y/util/
python gen-go-mapfish-framework.py x.y
}}}
 * edit go-mapfish-framework-x.y.py and check that {{{is_jython}}} is defined, if not update virtualenv
 * upload generated {{{go-mapfish-framework-x.y.py}}} script to {{{www.mapfish.org/downloads/}}}
{{{
scp go-mapfish-framework-x.y.py admin@www.mapfish.org:/var/www/www.mapfish.org/htdocs/downloads/
}}}

== Archive ==

 * export the tag
{{{
$ svn export http://www.mapfish.org/svn/mapfish/framework/server/tags/x.y mapfish-server-x.y
}}}
 * create the archive
{{{
$ tar cvzf mapfish-server-x.y.tar.gz mapfish-server-x.y
}}}
 * upload
{{{
$ scp mapfish-server-x.y.tar.gz admin@www.mapfish.org:/var/www/www.mapfish.org/htdocs/downloads/
}}}

== OSGeo Infrastructure ==

Make the go script available at http://download.osgeo.org/mapfish/:

 * scp go-mapfish-framework-x.y.py erilem@download.osgeo.org:/osgeo/download/mapfish

Update http://www.osgeo.org/mapfish, to change the number of the current release.
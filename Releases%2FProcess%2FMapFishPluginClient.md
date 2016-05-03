= Release Process for !MapFish plugin client =
[[PageOutline(2)]]

The pages lists the steps that must be achieved for releasing a new version of !MapFish server.

== SVN branch ==

 * create a branch of mapfish/framework/plugin/client/trunk/ and name it x.y (x and y are the major and minor release num, respectively)
{{{
svn copy http://www.mapfish.org/svn/mapfish/framework/plugin/client/trunk/ http://www.mapfish.org/svn/mapfish/framework/plugin/client/branches/x.y
}}}
 * check out the branch
{{{
svn co http://www.mapfish.org/svn/mapfish/framework/plugin/client/branches/x.y
}}}
 * ensure svn:externals property of {{{public}}} points to appropriate !OpenLayers and !GeoExt release tags (no branch, no trunk!), change it if necessary
{{{
svn propedit svn:externals mapfishpluginclient/template/+package+/public/lib
}}}

 * if svn:externals has been edited, commit the above, remove old svn:externals in {{{public}}} and update
{{{
svn ci -m "update svn:externals for OpenLayers and GeoExt"
rm -fr mapfishpluginclient/template/+package+/public/lib/openlayers
rm -fr mapfishpluginclient/template/+package+/public/lib/geoext
svn update
}}}
 * edit {{{setup.py}}} to set the revision number of !MapFish plugin client to x.y (look up every occurrence of the old revision number!), and to fix the revision number of its dependencies, then commit your changes
{{{
vim setup.py
svn ci -m "set the revision number of MapFish plugin client to x.y, and fix the revision number of its dependencies"
}}}

== SVN tag ==

 * create a tag of mapfish/framework/plugin/client/branches/x.y and name it x.y
{{{
svn copy http://www.mapfish.org/svn/mapfish/framework/plugin/client/branches/x.y http://www.mapfish.org/svn/mapfish/framework/plugin/client/tags/x.y
}}}

== Python Package Index ==

 * build and upload packages
{{{
$ cd /tmp
$ wget http://www.mapfish.org/downloads/virtualenv-1.3.3.py
$ python virtualenv-1.3.3.py env
$ mkdir dist
$ svn checkout http://www.mapfish.org/svn/mapfish/framework/plugin/client/tags/x.y plugin-client
$ source env/bin/activate
(env) $ easy_install pip
(env) $ cd plugin-client
(env) $ python setup.py develop
(env) $ pip freeze > /tmp/requirements.txt (edit this file and keep Paste*, Tempita, wsgiref, and svn+http*=mapfish.plugin.client-x.y)
(env) $ cd ..
(env) $ pip install -r /tmp/requirements.txt --download-dir=dist --no-install
(env) $ scp dist25/* admin@www.mapfish.org:/var/www/www.mapfish.org/htdocs/downloads/x.y/
(env) $ cd plugin-client
(env) $ python setup.py sdist
(env) $ scp dist/mapfish.plugin.client-x.y.tar.gz  admin@www.mapfish.org:/var/www/www.mapfish.org/htdocs/downloads/x.y
}}}
 * create the index
{{{
$ ssh admin@www.mapfish.org
$ cd /var/www/www.mapfish.org/htdocs/downloads/x.y/
$ rm -fr pkg/
$ python ../makeindex.py *
$ exit
}}}
 * register and upload to Pypi, follow http://docs.python.org/distutils/packageindex.html
{{{
$ cd plugin-client
$ python setup.py register
$ python setup.py sdist --formats=gztar,zip upload
}}}

== Archive ==

 * export the tag
{{{
$ svn export http://www.mapfish.org/svn/mapfish/framework/plugin/client/tags/x.y mapfish-plugin-client-x.y
}}}
 * create the archive
{{{
$ tar cvzf mapfish-plugin-client-x.y.tar.gz mapfish-plugin-client-x.y
}}}
 * upload
{{{
$ scp mapfish-plugin-client-x.y.tar.gz admin@www.mapfish.org:/var/www/www.mapfish.org/htdocs/downloads/
}}}
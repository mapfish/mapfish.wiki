This page gives the steps for installing the MapFish framework with pip in a distribute-based virtual environment.

"setuptools":http://pypi.python.org/pypi/setuptools is currently being replace by "distribute":http://pypi.python.org/pypi/distribute. Likewise, "pip":http://pypi.python.org/pypi/pip/0.6.1 is more and more used as a replacement to easy_install.

The steps:

# download and a recent version of virtualenv


$ cd /tmp
$ wget http://pypi.python.org/packages/source/v/virtualenv/virtualenv-1.4.3.tar.gz
$ tar xvzf virtualenv-1.4.3.tar.gz


# create a disribute-based virtual environment


$ python virtualenv-1.4.3/virtualenv.py --no-site-packages --distribute env


# activate the virtual environment


$ source env/bin/activate


# install MapFish


(env) $ pip install mapfish





# Status
This installation Guide for macOS is based on the one for Ubuntu.
The original text/statements are mentioned with //

Example:

// this text is originally for the Ubuntu Install and not valid for the macOS install.

**The install guide is not final. It stopps at the Mapnik Install with no solution. If you know any fix, please advise.**

# Install

Tutorial for installation of all third party software components needed to run MTB Map project. Following steps should work on **macOS**

## Development tools

// Original command for linux: sudo apt-get install git-core wget tar unzip bzip2 build-essential python-pip g++ gcc libxml2-dev libbz2-dev automake

// install git

    brew install wget

// tar, unzip, bzip2 seems to be preinstalled
// build-essential on macos is Xcode and its command-line tools

    brew install cmake

// ? pip covered by python install

    brew install python
 
// g++, gccc seems to be preinstalled
 
// ? brew install libxml2 ? needed?
 
// ? brew link libxml2 --force ? needed?
 
// libbz2 not found in brew! BZ2 Feature eventually covered by python?

    brew install automake

## PostgreSQL database

// sudo apt-get install postgresql-9.1 postgresql-contrib-9.1 postgresql-server-dev-9.1 postgresql-client-9.1

// https://endoflife.date/postgresql tells the oldest available version

// https://wiki.postgresql.org/wiki/Homebrew start Server & misc

    brew install postgresql@10

// postgresql-contrib is installed by postgre?

### Install spatial libraries
Projection library can be installed from packages. GDAL and GEOS are installed from source. We need current versions.

**Projection library**

// sudo apt-get install proj libproj-dev

    brew install proj


**GEOS**

Download and unpack source files. More up-to-date information can be found at http://trac.osgeo.org/geos/wiki/BuildingOnUnixWithAutotools

// wget http://download.osgeo.org/geos/geos-3.3.9.tar.bz2

// tar xvjf geos-3.3.9.tar.bz2

    wget http://download.osgeo.org/geos/geos-3.10.3.tar.bz2
    tar xvjf geos-3.10.3.tar.bz2


Build it in GEOS directory:

    ./configure
    make
    sudo make install

**GDAL**

Download and unpack source files. More up-to-date information can be found at http://trac.osgeo.org/gdal/wiki/BuildingOnUnix

// wget http://download.osgeo.org/gdal/1.10.1/gdal-1.10.1.tar.gz

    wget https://github.com/OSGeo/gdal/releases/download/v3.4.3/gdal-3.4.3.tar.gz

// tar xvfz gdal-1.10.1.tar.gz

    tar xvfz gdal-3.4.3.tar.gz

Change directory and build:

//    ./configure

Use brew config to find the Location of your Cellar. i.e. /opt/homebrew/Cellar/

    ./configure --with-python=python3 --with-proj=/opt/homebrew/Cellar/proj/9.1.0/
    make
    sudo make install
    
### PostGIS extension

Install version >= 2.1.0, more info here: 

// http://postgis.net/docs/manual-2.1/postgis_installation.html

https://postgis.net/docs/postgis_installation.html#PGInstall

//    wget http://download.osgeo.org/postgis/source/postgis-2.1.0.tar.gz

//    tar xvfz postgis-2.1.0.tar.gz

//    cd postgis-2.1.0

//    ./configure

//    make

//    sudo make install

    wget http://postgis.net/stuff/postgis-3.2.4.tar.gz
    tar -xvzf postgis-3.2.4.tar.gz
    cd postgis-3.2.4.tar.gz
    ./configure --with-pgconfig=/opt/homebrew/Cellar/postgresql@10/10.22_2/bin/pg_config --with-projdir=/opt/homebrew/Cellar/proj/9.1.0/ --without-protobuf

// --without-protobuf needed to get rid of error "unable to find protobuf-c/protobuf-c.h". Consequence: No PBF Support     


## Osm2pgsql

Download current GIT version, see http://wiki.openstreetmap.org/wiki/Osm2pgsql for more info. Installation is not necessary. You may want to read PBF files. Install following libraries:

//    sudo apt-get install libprotobuf-c0-dev protobuf-c-compiler

    brew install protobuf

//Now it is possible to compile Osm2pgsql from source:

//    git clone https://github.com/openstreetmap/osm2pgsql.git

//    cd osm2pgsql

//    ./autogen.sh

//    ./configure

//    sed -i 's/-g -O2/-O2 -march=native -fomit-frame-pointer/' Makefile

//    make

    brew install osm2pgsql

## Mapnik

Use latest stable version of mapnik, see 

// https://github.com/mapnik/mapnik/wiki/UbuntuInstallation 

https://github.com/mapnik/mapnik/wiki/MacInstallation_Homebrew

for current info. 

Install dependencies:

//    sudo apt-get install libicu-dev python-dev libfreetype6 libfreetype6-dev libjpeg-dev libltdl7 libltdl-dev libpng-dev libtiff-dev libcairo2 libcairo2-dev python-cairo python-cairo-dev libcairomm-1.0-1 libcairomm-1.0-dev ttf-unifont ttf-dejavu ttf-dejavu-core ttf-dejavu-extra python-nose clang libpq-dev
    sudo apt-get install libboost-filesystem1.48-dev libboost-program-options1.48-dev libboost-python1.48-dev libboost-regex1.48-dev libboost-system1.48-dev libboost-thread1.48-dev

libicu 
freetype6
jpeg
ltdv
png
tiff
cairo
unifont
dejavu
nose
clang
_pq
_boost

    brew install mapnik


//Download and install from source:

//    git clone https://github.com/mapnik/mapnik
    cd mapnik
    git checkout v2.2.0
    ./configure
    make
    sudo make install
    sudo ldconfig

Try to import mapnik library in python console. No output means success:

    python3
    >>> import mapnik
    >>> 

if you get ModuleNotFoundError: No module named mapnik:

------------
**PROGRESS STOPS HERE: FIX blow or search "brew python mapnik error"**


    ln -s /opt/homebrew/Cellar/python@3.10/3.10.6_2/Frameworks/Python.framework/Versions/3.10/lib/python3.10/site-packages/mapnik /Library/Python/2.5/site-packages/mapnik

['', '/opt/homebrew/Cellar/python@3.10/3.10.6_2/Frameworks/Python.framework/Versions/3.10/lib/python310.zip', '/opt/homebrew/Cellar/python@3.10/3.10.6_2/Frameworks/Python.framework/Versions/3.10/lib/python3.10', '/opt/homebrew/Cellar/python@3.10/3.10.6_2/Frameworks/Python.framework/Versions/3.10/lib/python3.10/lib-dynload', '/opt/homebrew/lib/python3.10/site-packages']

## Web server
We use web server Apache with mod_wsgi:

    sudo apt-get install apache2 apache2-prefork-dev apache2-utils

## Django and other python libs

    sudo pip install  "Django>=1.6,<1.7" django-transmeta South
    sudo apt-get install python-psycopg2
    sudo pip install Pillow numpy cairosvg

## Summary

Basic software needed to start development locally is installed. You can [[set up MTB map project | MTB-Map-Setup]] now. If you want to enable routing, follow [[Routing-Installation]] instructions. To set up tile serving functionality, see [[Tile-Server-Setup]]


REQUIREMENTS
------------
Python 3.8<br />
[PostgresSQL with PostGIS geo-aware extensions](https://docs.djangoproject.com/en/1.11/ref/contrib/gis/)   
Solr 3+  
Celery 3  

NOTES
------------
* In development, Footprints can be configured to use an in-memory Celery configuration and a simple search backend. 
* Footprints uses [SpatiaLite](https://docs.djangoproject.com/en/1.11/ref/contrib/gis/install/spatialite/) to run unit tests.
* See the [[Local Solr Instance]] page for more information on how to develop Footprints locally.

INSTALLATION
------------

0. If you are planning to contribute to the project, first fork the repository into your own account.

1. Clone Footprints into your local development environment.

2. Build the PostgresSQL database  
     A. [Make sure you have PostGIS installed and configured](https://docs.djangoproject.com/en/1.11/ref/contrib/gis/install/#spatial-database).  
     B. Create the database `createdb footprints`  

3. Customize settings  
    Create a local_settings.py file in the footprints subdirectory. Override the variables from `settings_shared.py` that you need to customize for your local installation. At a minimum, you will need to customize your `DATABASES` dictionary. See the [example local_settings.py](https://github.com/ccnmtl/footprints/blob/master/footprints/local_settings.py.example) file for more information.

4. Build
    Footprints uses a Makefile to control the build. Simply run `make` to build the virtualenv and run tests.

5. Sync the database

    `make migrate`

6. Run locally (during development only)  
    `make runserver`
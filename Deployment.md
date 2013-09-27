## Introduction
We host a free implementation of Cloud-COPASI at [cloud.copasi.org](cloud.copasi.org). However, if you would prefer, you can deploy your own implementation from the source code by following the instructions below.

## Prerequisites
The following software packages must be installed and configured:
* A Linux or UNIX system
* Python 2.7
* [LXML](http://lxml.de/)
* [MatPlotLib](http://matplotlib.org/)
* [Django](https://www.djangoproject.com/) version 1.5 or greater
* [South](http://south.aeracode.org/)
* [Boto][https://github.com/boto/boto)
* [Bosco](http://bosco.opensciencegrid.org/) (installed as a separate user - see below)
* [COPASI](http://www.copasi.org) (executable as a separate user - see below)
* A web server compatible with Django, such as Apache
* A database compatible with Django, such as PostGres, MySQL, Oracle and SQLite, along with an appropriate Python wrapper (see [here](https://docs.djangoproject.com/en/1.5/ref/databases/) for full details.
* Git

## Installation
### Database setup
A new database should be created, and username and password should be set up to allow Cloud-COPASI to access this database. Refer to your database documentation for details on how to do this. Initially this user must have permission to create tables in the database.



### User setup
For security reasons, Cloud-COPASI should run as its own user.
* `adduser cloud-copasi`
* `su cloud-copasi`
You should then install [Bosco](http://bosco.opensciencegrid.org/) in the home directory of the cloud-copasi user. You should also ensure that the CopasiSE binary is readable and executable by the cloud-copasi user.

Then, create a folder in which to install Cloud-COPASI, and ensure it is read/writeable by the cloud-copasi user. You should also create folders to store log files, user files, and ssh keypairs.

### Web interface Installation

Download the latest stable branch of the source code:
* `git clone git://github.com/edkent/cloud-copasi.git`

Rename the file cloud_copasi/settings.py.RENAME_ME to cloud_copasi/settings.py and fill in the details for the database, file locations, email settings etc.

Replace the file in your bosco installation bosco/bin/bosco_cluster with the customised file in cloud-copasi/bosco, and ensure that the copasise variable points to the location of the CopasiSE binary


Populate the database and create a superuser
* Add the Cloud-COPASI source folder to the python path
* `cd cloud-copasi`
* `export PYTHONPATH=$PYTHONPATH:/home/cloud-copasi/cloud-copasi`
* `export DJANGO_SETTINGS_MODULE=cloud_copasi.settings`
* `python manage.py syncdb`

And create the static files directory
* `python manage.py collectstatic`

Now, add Cloud-COPASI to the web server configuration. Cloud-COPASI can be run on any web server capable of running Django applications (see http://docs.djangoproject.com/en/1.2/howto/deployment/), though the Django documentation recommends using Apache with the mod_wsgi Python interface.

See http://docs.djangoproject.com/en/1.5/howto/deployment/modwsgi/ for general details on deployment. In Ubuntu, the general installation procedure is as follows:

* Ensure Apache and mod_wsgi are installed and configured correctly
* Configure the Apache site config by adding a new file to /etc/apache2/sites-available:
* `sudo touch /etc/apache2/sites-available/cloud-copasi`

And add the following configuration to this file:

    <VirtualHost *:80>
        ServerName domain.com
        ServerAlias cloudcopasi

        Alias /cloud-copasi/static/ /home/cloud-copasi/cloud-copasi/cloud_copasi/web_interface/templates/static-all/

        <Directory /home/cloud-copasi/cloud-copasi/cloud_copasi/web_interface/templates/static-all/>
            Order deny,allow
            Allow from all
        </Directory>
    
        Alias /cloud-copasi/admin/static /home/cloud-copasi/cloud-copasi/cloud_copasi/web_interface/templates/static-all/admin-media/
    
        <Directory /home/cloud-copasi/cloud-copasi/cloud_copasi/web_interface/templates/static-all/admin-media/>
            Order deny,allow
            Allow from all
        </Directory>

    WSGIDaemonProcess cloudcopasi user=cloud-copasi group=cloud-copasi threads=5 python-path=/home/cloud-copasi/cloud-copsai/
    WSGIProcessGroup cloudcopasi
    WSGIScriptAlias /cloud-copasi/ /home/cloud-copasi/cloud-copasi/cloud_copasi/wsgi.py


        <Directory /home/cloud-copasi/cloud-copasi/cloud_copasi/>
            Order deny,allow
            Allow from all
        </Directory>
    
        ErrorLog /var/log/apache2/error.log

        # Possible values include: debug, info, notice, warn, error, crit,
        # alert, emerg.
        LogLevel debug
    
        CustomLog /var/log/apache2/access.log combined
    
    </VirtualHost>

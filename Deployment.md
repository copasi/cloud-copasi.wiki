## Introduction
We host a free implementation of Cloud-COPASI at [cloud.copasi.org](cloud.copasi.org). However, if you would prefer, you can deploy your own implementation from the source code by following the instructions below.

## Requirements
The following software packages must be installed and configured:
* A Linux or UNIX system
* Python 2.7
* [LXML](http://lxml.de/) (handled by "pip install -r requirements.txt" - see below)
* [MatPlotLib](http://matplotlib.org/) (handled by "pip install -r requirements.txt" - see below)
* [Django](https://www.djangoproject.com/) version 1.11 or greater (handled by "pip install -r requirements.txt" - see below)
* [Boto](https://github.com/boto/boto) (handled by "pip install -r requirements.txt" - see below)
* [Bosco](http://bosco.opensciencegrid.org/) (installed as a separate user - see below)
* [COPASI](http://www.copasi.org) (executable as a separate user - see below)
* A web server compatible with Django, such as Apache
* A database compatible with Django, such as PostGres, MySQL, Oracle and SQLite, along with an appropriate Python wrapper (see [here](https://docs.djangoproject.com/en/1.11/ref/databases/) for full details.
* Git

## Installation
### User setup
For security reasons, Cloud-COPASI should run as its own user.
```shell
adduser cloudcopasi
su cloudcopasi
```
### Database
A PostGres database (on Ubuntu) example follows:
Install, if not already done.
```shell
sudo apt-get update
sudo apt-get install postgresql postgresql-contrib

```
A new database should be created, and username and password should be set up to allow Cloud-COPASI to access this database. Refer to your database documentation for details on how to do this. Initially this user must have permission to create tables in the database.

Eg.
Become the postgres user (default from installation), to gain (inherited) priviledges for the postgres administrative user.
```shell
sudo -i -u postgres
```

Use the psql interactive shell to connect to the database server. Then create the database and give your cloud_copasi_user (specified in ~/cloud-copasi/cloud_copasi/settings.py) the necessary permissions.
```shell
psql
psql (9.5.10)
Type "help" for help.

postgres=# CREATE DATABASE cloud_copasi_db;
CREATE DATABASE
postgres=# CREATE USER cloud_copasi_user WITH PASSWORD 'password';
CREATE ROLE
postgres=# ALTER ROLE cloud_copasi_user SET client_encoding TO 'utf8';
ALTER ROLE
postgres=# ALTER ROLE cloud_copasi_user SET default_transaction_isolation TO 'read committed';
ALTER ROLE
postgres=# ALTER ROLE cloud_copasi_user SET timezone TO 'UTC';
ALTER ROLE
postgres=# GRANT ALL PRIVILEGES ON DATABASE cloud_copasi_db TO cloud_copasi_user;
GRANT
postgres=# \q
logout
```
### Bosco
Bosco is a client, built on top of [HTCondor](https://research.cs.wisc.edu/htcondor/), which enables sending jobs via ssh, to resources using different batch job schedulers (PBS, Torque, SLURM, etc.)
It had been developed by [Open Science Grid](http://bosco.opensciencegrid.org/), but appears to be maintained/included as part of HTCondor. Packages are available for/in certain Linux distributions, 
but seem to have problematic defaults, not working well for a personal Bosco pool. So to avoid this, and separate dependencies from the operating system, let's just download the tarball. The download 
can be found [here](https://research.cs.wisc.edu/htcondor/downloads/). For an Ubuntu 16.4 system, I went for the Current Stable Release  condor-8.6.9-x86_64_Ubuntu16-stripped.tar.gz.
Unpack this in the home directory of the cloudcopasi user, and run the bosco install script.
```shell
tar -xvzf condor-8.6.9-x86_64_Ubuntu16-stripped.tar.gz
cd  condor-8.6.9-x86_64_Ubuntu16-stripped
./bosco_install
cd
```
If you get an error about not being able to find libgomp.so.1, or something, you can try to install that (Ubuntu), and try again.
```shell
sudo apt-get install libgomp1
```

This, by default, appears to install bosco into the cloudcopasi user's home directory (~/bosco). This is the default expected location in settings.py.EXAMPLE.

It looks like Bosco needs to some environment variables loaded, and to be started, if you want to test.
```shell
source bosco/bosco_setenv
bosco_start
```
### COPASI
You should also ensure that the CopasiSE binary is available, readable, and executable by the cloud-copasi user. E.g.
```shell
mkdir -p copasi/bin
cd copasi
wget https://github.com/copasi/COPASI/releases/download/Build-170/COPASI-4.22.170-AllSE.tar.gz
tar -xzvf COPASI-4.22.170-AllSE.tar.gz
cd bin
ln -s ../COPASI-4.22.170-AllSE/Linux64/CopasiSE
cd
```

You should also create folders to store log files, user files, and ssh keypairs.
```shell
mkdir log user-files instance_keypairs
```

### Web interface Installation

Download the latest stable branch of the source code:
```shell
git clone git://github.com/copasi/cloud-copasi.git
```

Copy settings.py.EXAMPLE to settings.py and fill in the details for the database, file locations. Eg.
```shell
cd cloud-copasi/cloud_copasi
cp settings.py.EXAMPLE settings.py
vim settings.py
cd
```

Copy the Copasi model file used in the cluster test into the copasi directory.
```shell
cp cloud-copasi/brusselator_scan_test.cps copasi/
```

Replace the file in your bosco installation (~/bosco/bin/bosco_cluster) with the customised file in cloud-copasi/bosco, and ensure that the copasise variable points to the location of the CopasiSE binary.
```shell
cd bosco/bin
mv bosco_cluster bosco_cluster.orig
cp ../../cloud-copasi/bosco/bosco_cluster .
cd
```
### Let our environment know . . .

Add the Cloud-COPASI source folder to the python path, and set the Django setting module:

```shell
export PYTHONPATH=$PYTHONPATH:/home/cloudcopasi/cloud-copasi
export DJANGO_SETTINGS_MODULE=cloud_copasi.settings
```
In bash, for example, those can be made persistent by putting those lines in a created `~/.bash_aliases` file (which is sourced by `~/.bashrc`).


### Python Depenencies
Let's use Python's virtualenv to sandbox your own versions of Python and the needed modules away from any system python packages, and try to ease replication of a working setup.

Chances are you already have Python installed. The current version of Cloud Copasi uses Python 2.7. Check this by . . .
```shell
python --version
```
Otherwise install Python 2.7.

pip is a tool for installing Python packages from the [Python Package Index](http://pypi.python.org/). Let's install pip.
```shell
sudo apt-get install python-pip
```

Now let's use pip to install virtualenv.
```shell
sudo pip install virtualenv
```

virtualenv is used to set up local directories for a separate Python, pip, and any python modules you want to install. It also includes shell commands which, when run (i.e. "sourced")
will set your PYTHONPATH to first look in your local environment for your Python stuff. This also loads a shell function to "deactivate" this behavior.
```shell
cd ~/cloud-copasi
virtualenv venv
```
. . . creates a an "venv" directory, which will be minimally populated with local versions of Python, pip, some shell code, etc.
Now let's "activate" our shell environment to set our shell's PYTHON_PATH to try and use any python stuff under our "venv" directory, before any system Python packages 
(and set the prompt to remind us of this state)
```shell
source venv/bin/activate
```
Now is where this sandboxing will help us. The pip now used will be the local one, and packages installed with that will now be installed under our "venv". We could now use pip to install
Django and the other Python dependencies, individually. But we can instead utilize a list of the exact packages, with versions, to tell pip what to install.
This has been saved in ~/cloud-copasi/requirements.txt ("pip freeze > requirements.txt" generated this from a working configuration). Tell pip to install these by . . .
```shell
pip install -r requirements.txt
```

While in the the ~/cloud-copasi directory run migrate, to create/update the Django website's data "model" in the database.

```shell
python manage.py migrate
```

And create the static files directory

```shell
python manage.py collectstatic
```
Install a web server, including wsgi interface, if that hasn't already been done.
E.g.:
```shell
sudo apt-get update
sudo apt-get install apache2 libapache2-mod-wsgi
```


Now, add Cloud-COPASI to the web server configuration. Cloud-COPASI can be run on any web server capable of running Django applications (see http://docs.djangoproject.com/en/1.11/howto/deployment/), though the Django documentation recommends using Apache with the mod_wsgi Python interface.

See http://docs.djangoproject.com/en/1.11/howto/deployment/wsgi/ for general details on deployment. In Ubuntu, the general installation procedure is as follows:

* Ensure Apache and mod_wsgi are installed and configured correctly
* Configure the Apache site config by adding a new file to /etc/apache2/sites-available:
* `sudo touch /etc/apache2/sites-available/cloud-copasi.conf`

And add the following configuration to this file:

    <VirtualHost *:80>
        ServerName domain.com
        ServerAlias cloudcopasi

        Alias /cloud-copasi/static /home/cloudcopasi/cloud-copasi/cloud_copasi/web_interface/templates/static-all/

        <Directory /home/cloudcopasi/cloud-copasi/cloud_copasi/web_interface/templates/static-all/>
            Require all granted
        </Directory>
    
        Alias /cloud-copasi/admin/static /home/cloudcopasi/cloud-copasi/cloud_copasi/web_interface/templates/static-all/admin-media/
    
        <Directory /home/cloudcopasi/cloud-copasi/cloud_copasi/web_interface/templates/static-all/admin-media/>
            Require all granted
        </Directory>

    WSGIDaemonProcess cloud-copasi user=cloudcopasi group=cloudcopasi threads=5 python-path=/home/cloudcopasi/cloud-copsai/ python-home=/home/cloudcopasi/cloud-copasi/venv
    WSGIProcessGroup cloud-copasi
    WSGIScriptAlias /cloud-copasi /home/cloudcopasi/cloud-copasi/cloud_copasi/wsgi.py


        <Directory /home/cloudcopasi/cloud-copasi/cloud_copasi/>
            Require all granted
        </Directory>
    
        ErrorLog /var/log/apache2/error.log

        # Possible values include: debug, info, notice, warn, error, crit,
        # alert, emerg.
        LogLevel debug
    
        CustomLog /var/log/apache2/access.log combined
    
    </VirtualHost>

Now enable the site, and reload apache
* `sudo a2ensite cloud-copasi`
* `sudo service apache2 reload`
### Background daemon installation

The background daemon runs in addition to the web server, and periodically polls the bosco queue for completed jobs. The background daemon is located in cloud_copasi/background_daemon/cloud_copasi_daemon.py, and can be started by adding the cloud-copasi source folder to the python path, and setting the DJANGO_SETTINGS_MODULE variable as above, and then running
* `python cloud_copasi_daemon.py start`

Alternatively (and recommended), you can add the daemon as a system process.For example, in Ubuntu, save the following code in /etc/init.d/cloud-copasi-daemon:

    #!/bin/bash
    ### BEGIN INIT INFO
    # Provides:          cloud_copasi_daemon
    # Required-Start:    $all
    # Required-Stop:     $all
    # Default-Start:     2 3 4 5
    # Default-Stop:      0 1 6
    # Short-Description: Start cloud copasi daemon
    # Description:       Enable service provided by cloud-coapsi daemon.
    ### END INIT INFO
    
    #Fill in the appropriate locations in the PYTHONPATH below.
    
    #Replace cloudcopasi with the username you wish to run the cloud-copasi-daemon as
    sudo -u cloudcopasi sh -c "export PYTHONPATH=$PYTHONPATH:/home/cloudcopasi/cloud-copasi; export PYTHONHOME=/home/cloudcopasi/cloud-copasi/venv; export DJANGO_SETTINGS_MODULE=cloud_copasi.settings; python /home/cloudcopasi/cloud-copasi/cloud_copasi/background_daemon/cloud_copasi_daemon.py $@"
    

And mark it as executable

`sudo chmod +x /etc/init.d/cloud-copasi-daemon`


Under Ubuntu/Debian, the update-rc.d command can be used to automatically add the appropriate links so that the daemon automatically starts on boot:

`sudo update-rc.d cloud-copasi-daemon defaults`


The daemon can now be started as follows:

`sudo /etc/init.d/cloud-copasi-daemon start`
or
`sudo service cloud-copasi-daemon start`

And stopped:

`sudo /etc/init.d/cloud-copasi-daemon stop`
or
`sudo service cloud-copasi-daemon stop`

# Upgrading
Upgrading to a new version of Cloud-COPASI requires a few simple steps:
* Stop the background daemon and web server
* Go to the cloud-copasi source folder, and run
* `git pull origin master`
* Add the source folder to the python path and add the DJANGO_SETTINGS_MODULE variables as above, and run:
* `python manage.py migrate`
* Start the web server
* Start the background daemon

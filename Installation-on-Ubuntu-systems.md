Those are a few steps to get a working production environment.


## Install dependencies
Install : redis,  libmagickwand, python pip, virtualenv,[virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/)[^1]

```
sudo apt-get install python-pip python-dev build-essential 
sudo pip install --upgrade pip 
sudo pip install --upgrade virtualenv 
sudo pip install --upgrade virtualenvwrapper
```

Miller makes use of Imagemagick features through [wand lib for python](http://docs.wand-py.org/en/0.4.4/) to create thumbnails for user uploaded resources: among them image resize and pdf snapshots.

	sudo apt-get install libmagickwand-dev

[^1]: To have virtualenwrapper always available, add the line `source /usr/local/bin/virtualenvwrapper.sh` to your bash_rc file to load virtualenvwrapper on startup.

### install redis
To install redis, see [redis quickstart](https://redis.io/topics/quickstart):


	wget http://download.redis.io/redis-stable.tar.gz
	tar xvzf redis-stable.tar.gz
	cd redis-stable
	make

In order to run the command `make test`, `tcl` should be installed in your system via `sudo apt-get install tcl8.5`. If everything works as expected, run `make install`, then try the command `redis-server`. If called with param daemonize, redis will run in background: `redis-server --daemonize yes`.




## Install Miller
Clone miller (we use a fake `/path/to/miller` dir here. Change to whatever location you use):

```
git clone https://github.com/resume-unilu/miller /path/to/miller
cd /path/to/miller
```

### install python packages 
Create a virtualenv for the miller project then install the required python packages:
	
	cd /path/to/miller
	mkvirtualenv miller
	pip install -r requirements.txt 

Not that the mysl qlib (mysqldb) is included into requirements.txt

## Configure Miller django project

	cd /path/to/miller
	cp miller/local_settings.py.example.py miller/local_settings.py

The variables set in the `local_settings` file will override those present in `settings.py`. ! Remember to change  the `SECRET_KEY` (e.g. try a django-secret-key-generator service) and the info about the database to be used: configs for DATABASES or STATIC_ROOT are in section 4.
Once done, install the db with `migrate`.
	
	cd /path/to/miller
	workon miller
	python manage.py migrate
	python manage.py createsuperuser	

We should also initialize versioning[^3] and search engine - Miller makes use of python WHOOSH:

	python manage.py task update_whoosh
	python manage.py init_git


Initialize with default tags:
	
	python manage.py loaddata miller.tag.json
	
Then test with: 
	
	python manage.py runserver 0.0.0.0:8000

If you see something on your browser, port 8000, then is time to setup the production environment - serving the platform with NGINX.


[^3]: Concerning git, you may want to start a git server somewhere. In this case, follow the git doc https://git-scm.com/book/en/v2/Git-on-the-Server-Setting-Up-the-Server or install gitlab and point to your `local_settings.GIT_ROOT`

## Setup a production environment (uWSGI + nginx)
This setup mostly follows [uwsgi documentation for Django and nginx](http://uwsgi-docs.readthedocs.io/en/latest/tutorials/Django_and_nginx.html).
Create and chown the dir where log files and static files will be stored. We're going to use `/var/www` for simplicity sake
	
	mkdir /var/www/miller
	sudo chown youruser:staff -R /var/www/miller 
	
Double check your `STATIC_ROOT` var in your `miller/local_settings.py` file, then run the collectstatic command:
	
	python manage.py collectstatic
	
### Install nginx

	sudo apt-get install nginx
	sudo service nginx start

if 80 is already used by apache, change the NGINX default port by editing the `/etc/nginx/sites-enabled/default` configuration. For instance, we can run NGINX behind 8080. In any case, check in your browser if NGINX serves the basic index page with the port yu've chosen with `http://localhost:8080/index.nginx-debian.html`.

### Configure Nginx 

Copy and edit the nginx config fiel according to your system requirements.

	cd /path/to/miller
	cp miller.nginx.conf.example miller.nginx.conf

Change the port then set the aliases for /static/ and /media/, they should be under the `/var/www/miller` we set some paragraphs above.
This way We let Nginx serve the static files and the public media contents directly.
Check the location of `uwsgi_params` and of the uwsgi socket.

	# miller.nginx.conf
	include     /path/to/miller/uwsgi_params;

Once done, just softlink the conf to nginx sites-available stuff, softlink to sites-enabled then **reload** nginx:


	sudo ln -s /path/to/miller/miller.nginx.conf /etc/nginx/sites-available/miller
	sudo ln -s /etc/nginx/sites-available/miller /etc/nginx/sites-enabled/miller
	sudo service nginx reload

This should not work, *not yet*. UWSGI is required to serve django fields, and we didn't configured yet. Check for errors: 

	sudo tail /var/log/nginx/error.log

Normally yous should see soething related to a `socket` ...


### Install uwsgi
UWsgi is the preferred way to work with nginx server.

Copy `miller.uwsgi.ini.example` file to `miller.uwsgi.ini`:

	cd /path/to/miller
	cp miller.uwsgi.ini.example miller.uwsgi.ini`


The content of the example file is:

	[uwsgi]
	uid = nginx
	gid = nginx
	
	chdir        = /home/youruser/miller
	module       = miller.wsgi
	home         = /home/youruser/.virtualenvs/miller
	master       = true
	processes    = 2
	socket       = /var/www/miller/miller.sock 
	chmod-socket = 777
	
	vacuum       = true
	daemonize    = /var/www/miller/uwsgi.log
	
	safe-pidfile = /var/www/miller/miller.pid
	harakiri = 20

Here, set the right configuration according to your system. Normally you should just change the `chdir` and the `home` properties.
The line 
	
	socket       = /var/www/miller/miller.sock 

tells nginx how to load miller behind uwsgi (the `uwsgi_pass` in nginx cofiguration).

See the doc for [uwsgi](http://uwsgi-docs.readthedocs.io/en/latest/)  for more information on how the dirfferent vars work.

### Configure UWSGI
Start uwsgi (with virtualenv activated) and check that everything works smoothly in your browser:

	cd /path/to/miller
	workon miller
	uwsgi --ini miller.uwsgi.ini 
	
Then you can deactivate the virtualenv and install uwsgi system-wide, with vassals and everything with sudo:

	deactivate
	sudo pip install uwsgi
	sudo mkdir /etc/uwsgi
	sudo mkdir /etc/uwsgi/vassals

	# Create a symlink for the `~/miller/miller.uwsgi.ini` file:

	sudo ln -s ~/miller/miller.uwsgi.ini /etc/uwsgi/vassals/
	
	# run the emperor
	uwsgi --emperor /etc/uwsgi/vassals
	
If and only if there are no errors, daemonize the emperor:

	sudo uwsgi --emperor /etc/uwsgi/vassals --daemonize /var/log/uwsgi-emperor.log

Make uWSGI startup when the system boots, edit `/etc/rc.local` and add:

	/usr/local/bin/uwsgi sudo uwsgi --emperor /etc/uwsgi/vassals --daemonize /var/log/uwsgi-emperor.log

### Configure UWSGI for systemd
The configuration is similar to the above, only the service file is new, and the `miller.uwsgi.ini` is split in 2 files.
So, 3 files are required for configuring uWSGI with systemd commands, such as:

	sudo systemctl start uwsgi.service
	sudo systemctl stop uwsgi.service
	[sudo] systemctl status uwsgi.service
	sudo systemctl enable uwsgi.service

File `uwsgi.service.example` should be renamed to `uwsgi.service`, and placed in `/etc/systemd/system/` directory.
This file points to the next file below.
File `emperor.ini.example` should be renamed to `emperor.ini`, and placed in `/etc/uwsgi/` directory.
This file then points to the next file below.
File `miller.uwsgi.ini.example2` should be renamed to `miller.uwsgi.ini`, and placed in `/etc/uwsgi/vassals/` directory.

`systemctl status uwsgi.service` outputs:

	● uwsgi.service - uWSGI
	   Loaded: loaded (/etc/systemd/system/uwsgi.service; disabled; vendor preset: enabled)
	   Active: active (running) since Mon 2017-05-15 15:41:23 CEST; 18h ago
	 Main PID: 8149 (uwsgi)
	   Status: "The Emperor is governing 1 vassals"
	    Tasks: 4
	   Memory: 99.5M
	      CPU: 6.765s
	   CGroup: /system.slice/uwsgi.service
		   ├─8149 /usr/local/bin/uwsgi --ini /etc/uwsgi/emperor.ini
		   ├─8152 /usr/local/bin/uwsgi --ini miller.uwsgi.ini
		   ├─8177 /usr/local/bin/uwsgi --ini miller.uwsgi.ini
		   └─8178 /usr/local/bin/uwsgi --ini miller.uwsgi.ini



### throubleshooting uwsgi
When you have troubles dealing with 502 gateway errors, permissions and uwsgi socket.
Please cfr this [complete stackoverflow answer](http://stackoverflow.com/questions/22071681/permission-denied-nginx-and-uwsgi-socket)

You can test your uwsgi configuration before running as daemon:

	cd /path/to/miller
	uwsgi --chdir=/path/to/miller --module=miller.wsgi:application \
	--master \
	--pidfile=/tmp/miller.pid \
	--socket=/var/www/miller/miller.sock \
	--vacuum \
	--harakiri=20 \
	--home=/path/to/.virtualenvs/miller
	--uid=www-data
	--gid=www-data

Note that `uid` and `gid` should be the same as nginx ones (`www-data` in our case).

Logs files:
/var/www/miller/uwsgi.log

## Supervisord
Supervisord is needed to run (and restart when needed) the `channel runworkers`, the `redis-server` daemon and `dapnhe asgi server` used by the realtime sockets or by django cahcing mechanism. 

	sudo apt-get install supervisor
	sudo easy_install supervisor

Copy the file miller.supervisor.conf.example file and edit it according to your own miller settings.

	cd /path/to/miller/
	cp miller.supervisor.conf.example miller.supervisor.conf 

Supervisor looks for configuration files in the `conf.d` dir. There we'll link our `miller.supervisor.conf` file so that it can be executed by supervisor.

	sudo ln -s /home/miller/miller/miller.supervisor.conf /etc/supervisor/conf.d/
	sudo service supervisor restart
	
Test that everything works with:

	sudo supervisorctl status

Check [supervisor documentation](http://supervisord.org/running.html) for further info.

## Perform unit tests
Run django test, using a test databse:

	python manage.py test


Without using a database backend, e.g. to test Zotero connection:

	python manage.py test miller.test.zotero.ZoteroTest --testrunner=miller.test.NoDbTestRunner
	
	
# Postgres

We used [generic installation of postgres](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-16-04) and a more specific [django integration](https://www.digitalocean.com/community/tutorials/how-to-use-postgresql-with-your-django-application-on-ubuntu-14-04)
Install postgres on ubuntu:
```
sudo apt-get update
sudo apt-get install postgresql postgresql-contrib
```

Then create the database and the user:

```
sudo su - postgres
psql


CREATE USER miller WITH PASSWORD 'XXXYYYzzz';
CREATE DATABASE miller;
GRANT ALL PRIVILEGES ON DATABASE miller TO miller;
ALTER ROLE miller SET client_encoding TO 'utf8';
ALTER ROLE miller SET default_transaction_isolation TO 'read committed';
ALTER ROLE miller SET timezone TO 'UTC';
```

To migrate from mysql, a [nodejs script](https://github.com/AnatolyUss/nmig) by [AnatolyUss](https://github.com/AnatolyUss) has been used.
After the migration, a few minor issues are still present.

```
ALTER TABLE public.actstream_action
    ALTER COLUMN public TYPE boolean USING CASE public WHEN 0 THEN false ELSE true END;
ALTER TABLE public.actstream_follow
    ALTER COLUMN actor_only TYPE boolean USING CASE actor_only WHEN 0 THEN false ELSE true END;
ALTER TABLE public.miller_document
    ALTER COLUMN locked TYPE boolean USING CASE locked WHEN 0 THEN false ELSE true END;

ALTER TABLE public.auth_user
    ALTER COLUMN is_superuser TYPE boolean USING CASE is_superuser WHEN 0 THEN false ELSE true END;
ALTER TABLE public.auth_user
    ALTER COLUMN is_staff TYPE boolean USING CASE is_staff WHEN 0 THEN false ELSE true END;
ALTER TABLE public.auth_user
    ALTER COLUMN is_active TYPE boolean USING CASE is_active WHEN 0 THEN false ELSE true END;
ALTER TABLE public.oauth2_provider_application
    ALTER COLUMN skip_authorization TYPE boolean USING CASE skip_authorization WHEN 0 THEN false ELSE true END;
ALTER TABLE public.social_auth_code
    ALTER COLUMN verified TYPE boolean USING CASE verified WHEN 0 THEN false ELSE true END;
```

### install mysql (deprecated)
Feel free to skip this session if you decided to use another database or mysql has already been configured for your system.

	sudo apt install mysql-server mysql-client
	sudo mysql_secure_installation
	
Then set the correct config for your system.
If there is no libmysql installed - or a proper `mysql_config` cannot be found[^2], we should install:
	
	sudo apt-get install libmysqlclient-dev

For mysql, create an user and create a database where he/she has all privileges granted:

	mysql -u root -p
	
	mysql> CREATE DATABASE miller;	
	mysql> CREATE USER 'miller'@'localhost' IDENTIFIED BY 'password';
	mysql> GRANT ALL PRIVILEGES ON resume . * TO 'resume'@'localhost';
	FLUSH PRIVILEGES
	
[^2]: cfr. this [stackoverflow question](http://stackoverflow.com/questions/19396616/environmenterror-mysql-config-not-found)



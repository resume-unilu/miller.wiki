Those are a few steps to get a working production mode for Miller.
It integrates the RESuME template.

# install nginx
```
sudo service nginx start
```
Change the NGINX default port if 80 is already used by apache by editing the `/etc/nginx/sites-enabled/default` vhost. In our exmple we will run NGINX behind 8080, so check in your browser if `http://localhost:8080/index.nginx-debian.html` works.


# install dependencies: redis, python pip, virtualenv libmagickwand
and [virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/), just need to add source file to your bashrc[^1]

```
sudo apt-get install python-pip python-dev build-essential 
sudo pip install --upgrade pip 
sudo pip install --upgrade virtualenv 
sudo apt-get install libmagickwand-dev
```

The default requirements.txt file contains the mysqldb library. Comment this line in requirements.txt OR install proper `mysql_config` env variables[^2]
```
sudo apt-get install mysql-server
sudo apt-get install libmysqlclient-dev
```

To install redis, see [redis quickstart](https://redis.io/topics/quickstart)

[^1]: add the line `source /usr/local/bin/virtualenvwrapper.sh` to your bash_rc file to load virtualenvwrapper on startup
[^2]: cfr. this [stackoverflow question](http://stackoverflow.com/questions/19396616/environmenterror-mysql-config-not-found)

# Installing Miller
Clone miller (we use a fake `/path/to/miller` dir here. Change to whatever location you use):

```
git clone https://github.com/resume-unilu/miller /path/to/miller
cd /path/to/miller
```

Create a virtualenv for the miller project then install the required python packages:
```
cd miller
mkvirtualenv miller
pip install -r requirements.txt 
```

Not that the mysl qlib (mysqldb) is included into requirements.txt

## Configure django project
```
cd /path/to/miller
cp miller/local_settings.py.example.py miller/local_settings.py
```

Change your configs for DATABASES or STATIC_ROOT in section 4
 Once done, test that everything is working

python manage.py migrate

## Configuration steps for Nginx 

Copy and edit the nginx config fiel according to your system requirements.

```
cd /path/to/miller
cp miller.nginx.conf.example miller.nginx.conf
```
Change the port then set the aliases for /static/ and /media/. In this installation we will user `/var/www/miller` as root to store the static files and serving the public media contents.
Check the location of `uwsgi_params` and of the uwsgi socket.
```
# miller.nginx.conf
include     /path/to/miller/uwsgi_params;
````
Once done, just softlink the conf to nginx sites-available stuff, softlink to sites-enabled then **reload** nginx:

```
sudo ln -s /path/to/miller/miller.nginx.conf /etc/nginx/sites-available/miller
sudo ln -s /etc/nginx/sites-available/miller /etc/nginx/sites-enabled/miller
sudo service nginx reload
```
This should not work, *not yet*. UWSGI is required to serve django fields, and we didn't configured yet. Check for errors: 
````
sudo tail /var/log/nginx/error.log
```

## install and configure UWSGI
Follow the quickstart for UWSGI [http://uwsgi-docs.readthedocs.io/en/latest/WSGIquickstart.html]

Those are a few steps to get a working production mode for Miller.
It integrates the RESuME template.

# install nginx
```
sudo service nginx start
```
Change the NGINX default port if 80 is already used by apache by editing the `/etc/nginx/sites-enabled/default` vhost. In our exmple we will run NGINX behind 8080, so check in your browser if `http://localhost:8080/index.nginx-debian.html` works.


# install puython pip and virtualenv 
and [virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/), just need to add source file to your bashrc[^1]

```
sudo apt-get install python-pip python-dev build-essential 
sudo pip install --upgrade pip 
sudo pip install --upgrade virtualenv 
```

The default requirements.txt file contains the mysqldb library.
```
sudo apt-get install mysql-server
```

[^1]: add source /usr/local/bin/virtualenvwrapper.sh to your bash_rc file

Clone miller:

```
git clone https://github.com/resume-unilu/miller
cd miller
```

Create a virtualenv for the miller project then install the required python packages:
```
cd miller
mkvirtualenv miller
pip install -r requirements.txt 
```

Not that the mysl qlib (mysqldb) is included into requirements.txt



## Nginx / UWSGI server
Follow the quickstart for UWSGI [http://uwsgi-docs.readthedocs.io/en/latest/WSGIquickstart.html]

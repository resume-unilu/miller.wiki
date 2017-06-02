Miller is the django app for **storytelling**

## Summary

1. step by step [installation on ubuntu](Installation-on-Ubuntu-systems) with [nginx](https://www.nginx.com/), [supervisord](http://supervisord.org/) and [uwsgi](http://uwsgi-docs.readthedocs.io/)
2. about the [data model](Data-Model)
3. [REST api](API) documentation
4. [Bulk import from google spreadsheet](Bulk-import-of-tags-and-documents) of **tags** and **documents**

## Features
1. git versioned markdown for each **story** with [gitpython](http://gitpython.readthedocs.io/en/stable/)
2. using awesome [whoosh](https://whoosh.readthedocs.io) search engine
3. pushing websocket notification with [django-channels](https://channels.readthedocs.io/en/stable/)
4. Oauth2 authentication mechanism for miller API with [django-oauth-toolkit](https://django-oauth-toolkit.readthedocs.io/en/latest/)
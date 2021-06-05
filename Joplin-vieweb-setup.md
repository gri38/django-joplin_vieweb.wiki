This page will explain how to install joplin-vieweb with daphne and gninx and Let's encrypt for TLS.

* Let's install joplin-vieweb in a python venv in ~/.joplin-vieweb:
```
mkdir ~/.joplin-vieweb
cd ~/.joplin-vieweb
python3 -m venv venv
. venv/bin/activate
pip install --upgrade pip
pip install django-joplin-vieweb
```
* Let's install web server stuff:
```
pip install daphne
pip install Twisted[tls,http2]
```
On you operating system, ensure you have nginx. For me: `sudo apt install nginx`
* let's setup a django project named joplinweb
```
django-admin startproject joplinweb
cd joplinweb
```
Edit joplinweb/settings.py and add or modify:
```
DEBUG = False

ALLOWED_HOSTS = ["guillot.fr.nf", "192.168.21.8"]

INSTALLED_APPS = [
    'joplin_vieweb',
   ...
]

MIDDLEWARE = [
   ...
    'whitenoise.middleware.WhiteNoiseMiddleware',
]

STATIC_URL = '/static/'
import os
STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')

# Joplin variables
JOPLIN_SERVER_URL="http://127.0.0.1"
JOPLIN_SERVER_PORT=41184
JOPLIN_SERVER_TOKEN="1234567890987654321"
JOPLIN_LOGIN_REQUIRED=True
```
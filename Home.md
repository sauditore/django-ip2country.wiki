Welcome to the django ip2country wiki!

## How to install :
1. Download Zip or Clone the `ip2country` folder or just type : `pip install django-ip2country`
2. Copy Folder and its contents to your django application.
3. In `settings.py` file, `INSTALLED_APPS` variable, add : `ip2country`
4. In `settings.py` file, `context_processors` variable, add : `ip2country.context_processors.ip2country_get_ip`
5. Run this : `manage.py makemigrations ip2country`
6. Run this : `manage.py migrate`
7. Run this : `manage.py loaddata data.json`

Restart Server and you're Done! 

## How to use?
So, lets use it in a template : 

1. `{% load i2c %}`
2. you can do this : `ip address : {{ ip_address|ipc }}`
3. you can use ip_address every where in your template.

And if you want to use this in your code :
1. `from ip2country.utils import get_country_from_ip`
2. `get_country_from_ip('212.16.93.0')`


### Feel Free to contact ;)

saeed Auditore
# How to Setup for Production using UWSGI and Apache

## Requuirements
- Python Version >= 3.6 must be installed
- MongoDB Server must be Installed
- Apache Mod UWSGI must be Installed and activated
- UWSGI and the python3 Plugin of UWSGI must be installed

## First Steps:
Use all the Steps described in [[Download-Code]] to prepare the Installation. I would recommend doing that in a Folder like /var/www.
This would end in /var/www/cmdb-syncer which I use for this Tutorial.

Make sure to copy ./application/config.py.example to ./application/config.py. Adjust the BASE_PREFIX in this config to the Path you want to use on your server. For example https://checkmk-server.de/hostapi would be BASE_PREFIX='/hostapi/'

Use the Steps described in [[Manual]] to Create the Python Virtual Environment and the Manual Run to Verify that the Application is Working.

## Setup Uwsgi
In ./deploy_configs you will find the example_apache/ Folder. Use the uwsgi-config.ini and copy it to /etc/uwsgi.d/ or depending on your Linux Distribution to the Folder for the config files. You should rename the file like hostapi.ini
If you used different Paths, you need to update them in the ini file.

Restart UWSGI with service uwsgi restart.

## Setup Apache
Also in the example_apache folder, there is an apache_config.conf. Copy it, depending on your Linux Distribution, to /etc/apache2/conf.d, /etc/httpd/conf.d or so on. 
In this file, you can change the Path for the Application. Make sure to adjust the BASE_PREFIX as described before in case of changes.
Also rename it as you need and Restart Apache.

## Final
Create a [[Frontend-Login]] User and go to the [[Frontend]].
If you left all examples as they are, it would be http[s]://servername/hostapi/admin





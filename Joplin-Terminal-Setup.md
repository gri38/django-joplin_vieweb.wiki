This page explains briefly how I installed Joplin terminal (it was quite hard to get a token).  
# Install Joplin Terminal and configure
- I had to install:  
`sudo apt-get install -y libsecret-1-dev`
- Install Joplin Terminal following [the doc](https://joplinapp.org/terminal/), especially:
  - Configure the cloud
  - Configure synchro (I let defaut setting: 5 min)
  - launch server: `joplin server start`
- Once server was launched: no way to get the API token: I had to write it:
  - To get the token: `sqlite3 ~/.config/joplin/database.sqlite "select value from settings where key = 'api.token'"`: nothing...
  - To set a token: `sqlite3 ~/.config/joplin/database.sqlite "INSERT INTO settings ('key', 'value') VALUES('api.token', '1234567890987654321')"`
  - Check token by sqlite ... select.
  - Use this token in settings.py
# Configure synchro
You can choose how you want to synchronize your notes, however this way of doing will enable the synchro feature in joplin-vieweb.
This will allow:
- To synchronize automatically once a day
- To see last synchro date on joplin-vieweb
- To manually trig a synchro

If you need a more configurable way of doing, ask.

- Download [synchro script](https://raw.githubusercontent.com/gri38/django-joplin_vieweb/master/env/joplin_synch.sh)
- Edit to set joplin_profile to your suitable location
- Copy to /etc/cron.daily 
- Ensure it's executable: `sudo chmod +x /etc/cron.daily/joplin_synch.sh`

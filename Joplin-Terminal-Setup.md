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

This page explains briefly how I installed Joplin terminal (it was quite hard to get a token).  
# Install Joplin Terminal and configure
- I had to install:  
`sudo apt-get install -y libsecret-1-dev`
- Install Joplin Terminal following [the doc](https://joplinapp.org/terminal/), especially:
  - make the symlink so `joplin` is a command known by the system
  - Configure the cloud
  - Set a token ([it seems you have to do it by hand](https://discourse.joplinapp.org/t/joplin-termin-token-deleted/17765): no command in joplin terminal to enable clipper
    - you can check if a token is set with this command: `sqlite3 ~/.config/joplin/database.sqlite "select value from settings where key = 'api.token'"`
    - no token should be returned: add it with the command: `sqlite3 ~/.config/joplin/database.sqlite "INSERT INTO settings ('key', 'value') VALUES('api.token', '1234567890987654321')"`
    - Use this token in settings.py
    - Be careful: each time you use joplin command (for instance for a sync: the token is deleted !)
  - launch server: `joplin server start`

  

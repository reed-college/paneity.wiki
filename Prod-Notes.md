## Updating the server
1. `cd` in to the project repo
2. `git pull`
3. `touch ~/paneity/tmp/restart.txt`

Your changes should be there!

## Other scattered notes
The apache configuration is located at `/etc/apache2/sites-available/paneity.conf`

The `paneity/wsgi.py` symlink should point to `paniety/wsgi_prod.py` rather than `paneity/wsgi_dev.py`
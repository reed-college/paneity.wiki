Here is how to start running the project!
1. Make a new virtualenv with python 3.6. If you have virtualenvwrapper, you can do this with `mkvirtualenv paneity -p python3`. Afterwords, type `python -V` to make sure you have the right version.
2. Install postgres. If you're on a mac, the easiest way to do that is with the [postgres app.](https://postgresapp.com/)
3. Clone the repo. `git clone --recursive git@github.com:reed-college/paneity.git` or `git clone https://github.com/reed-college/paneity.git`
4. install the packages. `cd` into the repo and type `pip install -r requirements.txt`
5. Set up postgres. 
    1. Open psql, or if you're in the postgres app click the '⛁' symbol that says 'postgres' below it.
    2. Type the commands on [this page](https://github.com/reed-college/paneity/wiki/Postgres-Set-Up)
6. `python manage.py migrate`
7. `python manage.py runserver`
8. Go to `localhost:8000` in your browser and there should be something there!

Now you can [set up react](https://github.com/reed-college/paneity/wiki/React-Set-Up) if you want to. That part's optional.
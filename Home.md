# How to host this project on [Render](https://render.com/)

***
If you want to host django project on web you need to use MySQL, PosgreSQL, MongoDB etc. But the package that connect mongoDB to django name is djongo that is under the testing. I was facing lots of error then I choose PosgreSQL

1. First of all you need four packages:

* [python-dot-env](https://pypi.org/project/python-dotenv/) or [django-environ](https://pypi.org/project/django-environ/)
* [dj-database-url](https://pypi.org/project/dj-database-url/)
* [gunicorn](https://docs.gunicorn.org/en/stable/install.html)
* [psycopg2-binary](https://pypi.org/project/psycopg2-binary/)

2. Configuration 

* For [django-environ](https://pypi.org/project/django-environ/)create `.env` at the directory of `settings.py` and at `settigns.py` add below code 
```
import environ


env = environ.Env()
environ.Env.read_env()
```

*  Add below code on the `settings.py` file
```
import dj_database_url
```
* 


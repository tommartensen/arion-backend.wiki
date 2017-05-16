# Database

A relational database server is recommended for production, e.g. MySQL or Postgres (preferred and documented).

To run a Postgres server and create a database for the project in a Docker environment, execute this command: 

```docker run --name arion-database -d -e POSTGRES_USER=root -e POSTGRES_PASSWORD=toor -p 5432:5432 -e POSTGRES_DB=arionbackend postgres:latest```

This will give you a running Postgres server on [DOCKER IP]:5432 with user: root and password: toor. You might want to change that.

Then, in your ```local_settings.py``` add something like these lines:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'arionbackend',
        'USER': 'root',
        'PASSWORD': 'toor',
        'HOST': '[DOCKER IP]',
        'PORT': '5432',
    }
}
``` 

and execute ```python manage.py migrate``` before your first start of the backend.
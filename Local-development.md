# Introduction

For local development, one needs to install [Docker](https://www.docker.com/) and [docker-compose](https://docs.docker.com/compose/).

## Getting started

First, clone the repository:

```bash
git clone https://github.com/mimischi/django-clock.git --branch develop
cd django-clock
```

Next build the `web` (django) and `db` (postgres) containers:

```bash
docker-compose build
```

Run all database migrations to create the needed database scheme.

```bash
docker-compose run --rm web python manage.py migrate
```

Now that both containers are built, create a superuser. This way, you can access the admin page.

```bash
docker-compose run --rm web python manage.py createsuperuser
```

You're now ready to actually start the container and edit some code!

```bash
docker-compose up -d
```

The web page is available via `localhost:8000`.
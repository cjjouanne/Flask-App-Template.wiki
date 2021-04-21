## General Structure

```
├── my_app/
│   │
│   ├── __init__.py
│   ├── forms.py
│   ├── models.py
│   ├── routes.py
│   └── templates/
│        │
│        └── home.html
├── Dockerfile
├── docker-compose.yml
├── init-letsencrypt.sh
├── local-docker-compose.yml
├── requirements.txt
├── run.py
└── wsgi.py
```
### `run.py` & `wsgi.py`
This files are used to execute the app in different environments. `run.py` is for development, and `wsgi.py` is for production server.

### `Dockerfile`
Creates a docker image for the flask app.

### `docker-compose.yml` & `local-docker-compose.yml`
gets running all the services contained on each file such as **Redis**, **Nginx** and **PostreSQL**. `local-docker-compose.yml` is for development environment and `docker-compose.yml` is for production. 
> To learn more about production click [here](https://github.com/EABModel/Flask-App-Template/wiki/Production)

### `init-letsencrypt.sh`
`init-letsencrypt.sh` fetches and ensures the renewal of a Let’s Encrypt certificate for one or multiple domains in a docker-compose setup with nginx. This is useful when you need to set up nginx as a reverse proxy for an application. Read more about this script [here](https://github.com/wmnnd/nginx-certbot)

### `__init__.py`
In this file you init things such as database, mailing, cache, and some other config variables related directly to the app itself.

### `models.py`
In this file you add the models. Currently contains `User` and `Subscription` models.

### `forms.py`
Use `WTForms` in this file to create forms that are easy to validate. You can set parameters and validators according to your needs.

### `routes.py`
This file contains routes and other functions used to generate the views, get the required data, etc. This file also access to the `templates/` folder to load `.html` code for the views.
# Setting Up a Django REST Framework Project

This guide details the steps to establish a Django REST Framework project for building web APIs.

## Prerequisites

Python 3 (check version with `python3 --version`)

## 1. Create a Virtual Environment (Recommended)
A virtual environment isolates project dependencies from your system-wide Python installation, promoting maintainability and avoiding conflicts.

```bash
python3 -m venv .venv
```

## 2. Activate the Virtual Environment

```bash
source . .venv/bin/activate  # Linux/macOS
.venv\Scripts\activate.bat  # Windows
```

## 3. Install Django and Django REST Framework
Within your activated virtual environment, install required packages:

```bash
pip install django djangorestframework
```

## 4. Create a Django Project
Initialize a new Django project in the current directory:

```bash
django-admin startproject communiche .
```

## 5. Run the Development Server

Start the built-in Django development server to test your API:

```bash
python manage.py runserver
```

## 6. Create a Superuser (Optional)
This step is optional but recommended for managing user accounts in Django's admin interface:

```bash
python manage.py createsuperuser
```

## 7. Endpoint creation
Endpoints are created in `views.py`

Follow the prompts to create a superuser with a username, email address, and password. You'll use these credentials to log in to the admin panel (usually at `http://127.0.0.1:8000/admin/`).

Other concepts to consider for development
* serializers
* model
* `mysql` connection
* `rest_framework` response
* `rest_framework` decorators
* python interpreter related to `.venv`

### Tutorials and resources followed
* [VS Code Django Tutorial](https://code.visualstudio.com/docs/python/tutorial-django#_work-with-data-data-models-and-migrations)
* [Python Django tutorial for beginners](https://youtu.be/rHux0gMZ3Eg?si=BGP2LTZZznGS2exM)
* [Django Rest Framework - Build an api from stratch](https://youtu.be/i5JykvxUk_A?si=kUNd2tjQwH8E4pt4)


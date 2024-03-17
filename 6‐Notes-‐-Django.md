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






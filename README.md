# Django Basic

A basic Django project that demonstrates a simple HTTP response.

## Requirements

- Python 3.12 or newer
- Django 6.1.4

## Setup

From the project root, create and activate a virtual environment:

```powershell
py -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
python -m pip install django==6.1.4
```

If PowerShell blocks script activation, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\\.venv\\Scripts\\Activate.ps1
```

Initialize the SQLite database:

```powershell
cd djangoBasic
python manage.py migrate
```

## Run the Development Server

```powershell
python manage.py runserver
```

Open [http://127.0.0.1:8000/hello/](http://127.0.0.1:8000/hello/) to see `Hello,World!`.

The Django administration interface is available at [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/).

## Useful Commands

```powershell
python manage.py check
python manage.py createsuperuser
python manage.py shell
```

## Project Structure

```text
djangoBasic/
  manage.py
  db.sqlite3
  djangoBasic/
    settings.py
    urls.py
    views.py
    wsgi.py
    asgi.py
```

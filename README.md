# bookbookmarks

Social bookmarking site from 'Django 3 By Example' (ch. 4–6): accounts, profiles, social/HTTPS auth and an image-bookmarking bookmarklet.

## Use cases

- Reference for Django authentication, profiles and social login
- Learning to build a bookmarklet that saves images from any site

## Features

- Login/logout, registration and password change/reset with built-in auth views
- User profiles with photo
- Custom email authentication backend
- Image bookmarking (where included)

## Tech stack

Python, Django 3, Pillow, social-auth-app-django, django-extensions

## Getting started

```bash
python -m venv .venv && source .venv/bin/activate
pip install django pillow social-auth-app-django django-extensions
python manage.py migrate
python manage.py runserver   # http://127.0.0.1:8000
```

## Usage

Register an account, edit your profile, then bookmark images.

## Project structure

- `account/`: authentication and profiles
- `bookmarks/`: settings
- `images/`: bookmarked images (if present)

## Status

Learning project ('Django 3 By Example', ch. 4–6).

# HIGHHX Anime

HIGHHX Anime is an anime information and community website inspired by MyAnimeList, IMDb and Wikipedia.

The main purpose of this project is to help users discover anime, learn about characters, read reviews and interact with other anime viewers. Authorized content owners can add and update anime and character information.

## Planned Features

- User registration, login and logout
- User profiles
- Anime and character information
- Anime watchlist
- Ratings and reviews
- Likes
- Following and followers
- Threaded comments
- Content management
- Authorization
- Error handling

## Additional Features

- Community contributions
- Character favorites
- Search using Elasticsearch
- Exporting user data using Celery

## Technologies Used

- Python
- Django
- HTML
- CSS
- JavaScript
- SQLite
- PostgreSQL
- Git and GitHub
- Render

## Documentation

- [User Personas](docs/user-personas.md)
- [User Stories](docs/user-stories.md)
- [ER Diagram](docs/er-diagram.md)
- [Wireframes](docs/wireframes.md)

## Local Setup

Clone the repository:

```bash
git clone https://github.com/manish08k/highhxanime.git
cd highhxanime
```

Create a virtual environment:

```bash
python3 -m venv .venv
```

Activate the virtual environment:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Apply database migrations:

```bash
python manage.py migrate
```

Start the development server:

```bash
python manage.py runserver
```

Open http://127.0.0.1:8000 in the browser.

## Deployment

The project will be deployed on Render.

Build command:

```bash
bash build.sh
```

Start command:

```bash
gunicorn config.wsgi:application
```

## Live Website

To be updated after deployment.

## Project Status

Currently in the initial development stage. The software requirements and database design are being prepared before implementing the features.

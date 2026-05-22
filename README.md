# Django CMS System

<p align="center">
  <img src="docs/images/logos/logo.png" alt="Django CMS System" width="200"/>
</p>

<p align="center">
  A production-grade Content Management System built with Django, containerized with Docker, and extended with real-time communication and live analytics — designed for teams that need a reliable, scalable foundation for managing digital content.
</p>

---

## What This Project Is

Django CMS System is a full-stack content management platform that goes beyond the basics. It combines a structured Django backend with a modern frontend toolchain, a PostgreSQL database, and real-time capabilities powered by Django Channels. Whether you are managing a blog, a corporate portal, or a multi-author publication platform, this system gives you the infrastructure to do it cleanly and at scale.

The project is fully containerized using Docker and Docker Compose, making it straightforward to spin up in any environment without manual dependency configuration.

---

## Table of Contents

- [Tech Stack](#tech-stack)
- [Key Features](#key-features)
- [Project Structure](#project-structure)
- [Screenshots](#screenshots)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Running with Docker](#running-with-docker)
  - [Running Locally without Docker](#running-locally-without-docker)
  - [Environment Configuration](#environment-configuration)
- [Real-Time Features](#real-time-features)
- [Analytics Dashboard](#analytics-dashboard)
- [Dependencies](#dependencies)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

---

## Tech Stack

**Backend**
- Python 3.x
- Django
- Django Channels (WebSocket support)
- Django REST Framework
- PostgreSQL via psycopg2-binary
- Redis (message broker for Channels)
- Celery (background task queue)

**Frontend**
- Node.js
- Tailwind CSS
- JavaScript
- HTML5
- Chart.js (analytics dashboard)

**Infrastructure**
- Docker
- Docker Compose
- Nginx (reverse proxy)
- Whitenoise (static file serving)

---

## Key Features

**Content Management**
- Dynamic page and post creation with rich text editor
- Media library with image and file upload management
- Category and tag-based content organization
- Custom URL routing per content type
- Draft, published, and scheduled content states

**User and Access Control**
- Role-based access control: Admin, Editor, Author, Viewer
- User registration, login, and profile management
- Permission-scoped views and actions per role

**Real-Time Chat**
- Built-in real-time messaging between authenticated users
- WebSocket-powered via Django Channels and Redis
- Chat history stored per session with read receipts

**Real-Time Analytics Dashboard**
- Live visitor tracking and page view counters
- Content performance metrics updated in real time
- User activity feed and session data
- Visual charts rendered with Chart.js

**Developer Experience**
- Fully containerized with Docker and Docker Compose
- REST API for headless CMS usage
- Background task processing with Celery
- Environment-based configuration via python-decouple

---

## Project Structure

```
Django_CMS_System/
├── cms/                        # Core CMS application
├── pages/                      # Dynamic page management
├── media_library/              # File and image uploads
├── users/                      # Authentication and roles
├── chat/                       # Real-time chat module
├── analytics/                  # Real-time analytics dashboard
├── api/                        # REST API endpoints
├── static/                     # Static assets
├── templates/                  # HTML templates
├── docker/
│   ├── Dockerfile
│   ├── docker-compose.yml
│   └── nginx.conf
├── docs/
│   └── images/
│       ├── screenshots/
│       └── logos/
├── requirements.txt
├── package.json
├── tailwind.config.js
├── manage.py
└── README.md
```

---

## Screenshots

**Home Page**

![Home Page](docs/images/screenshots/home.png)

**Content Dashboard**

![Content Dashboard](docs/images/screenshots/dashboard.png)

**Page Editor**

![Page Editor](docs/images/screenshots/editor.png)

**Media Library**

![Media Library](docs/images/screenshots/media.png)

**Real-Time Chat**

![Real-Time Chat](docs/images/screenshots/chat.png)

**Analytics Dashboard**

![Analytics Dashboard](docs/images/screenshots/analytics.png)

**Admin Panel**

![Admin Panel](docs/images/screenshots/admin.png)

---

## Getting Started

### Prerequisites

Before you begin, ensure the following are installed on your system:

- Docker and Docker Compose
- Git

If you prefer to run the project without Docker:

- Python 3.8 or higher
- Node.js and npm
- PostgreSQL
- Redis

---

### Running with Docker

This is the recommended method. Docker handles all services including the database, Redis, and the application server.

1. Clone the repository:

```bash
git clone https://github.com/MisganaShimelis/Django_CMS_System.git
cd Django_CMS_System
```

2. Copy the environment file and configure your variables:

```bash
cp .env.example .env
```

3. Build and start all services:

```bash
docker-compose up --build
```

4. In a separate terminal, run migrations and create a superuser:

```bash
docker-compose exec web python manage.py migrate
docker-compose exec web python manage.py createsuperuser
```

5. Visit `http://localhost` in your browser. The admin panel is at `http://localhost/admin`.

---

### Running Locally without Docker

1. Clone the repository and navigate into it:

```bash
git clone https://github.com/MisganaShimelis/Django_CMS_System.git
cd Django_CMS_System
```

2. Create and activate a virtual environment:

```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

3. Install Python dependencies:

```bash
pip install -r requirements.txt
```

4. Install Node.js dependencies and build Tailwind CSS:

```bash
npm install
npm run build
```

5. Apply migrations and create a superuser:

```bash
python manage.py migrate
python manage.py createsuperuser
```

6. Start Redis (required for real-time features):

```bash
redis-server
```

7. In a separate terminal, start the Celery worker:

```bash
celery -A django_cms worker --loglevel=info
```

8. Start the development server:

```bash
python manage.py runserver
```

Visit `http://127.0.0.1:8000` to access the application.

---

### Environment Configuration

Create a `.env` file in the root directory with the following variables:

```env
SECRET_KEY=your_django_secret_key
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

DB_NAME=your_database_name
DB_USER=your_database_user
DB_PASSWORD=your_database_password
DB_HOST=localhost
DB_PORT=5432

REDIS_URL=redis://localhost:6379/0

EMAIL_HOST=smtp.your-email-provider.com
EMAIL_PORT=587
EMAIL_HOST_USER=your_email@example.com
EMAIL_HOST_PASSWORD=your_email_password

CELERY_BROKER_URL=redis://localhost:6379/0
CELERY_RESULT_BACKEND=redis://localhost:6379/0
```

---

## Real-Time Features

The real-time chat and analytics features are powered by Django Channels and Redis working together over WebSocket connections.

When a user opens the chat interface, a WebSocket connection is established and maintained for the duration of the session. Messages are delivered instantly without page refresh. Chat history is persisted in the database and loaded on reconnect.

The analytics dashboard listens to a separate WebSocket channel that pushes live updates — including active visitor counts, page views, and user events — every few seconds. No manual refresh is needed.

To ensure these features work correctly, Redis must be running before starting the Django server, whether locally or via Docker.

---

## Analytics Dashboard

The analytics module tracks and displays the following metrics in real time:

- Active users currently on the site
- Page views per content item
- Top performing pages by visit count
- User registration and login activity over time
- Content creation and update frequency

All charts are rendered using Chart.js and update automatically via WebSocket without requiring a page reload.

---

## Dependencies

Key Python packages used in this project:

```
Django
psycopg2-binary
channels
channels-redis
djangorestframework
django-allauth
django-crispy-forms
Pillow
whitenoise
celery
redis
python-decouple
django-ckeditor
django-cors-headers
```

Node.js dependencies are listed in `package.json` and cover the Tailwind CSS build pipeline and frontend tooling.

---

## Contributing

Contributions are welcome and appreciated. To get started:

1. Fork this repository
2. Create a new feature branch:

```bash
git checkout -b feature/your-feature-name
```

3. Make your changes and commit them:

```bash
git commit -m "Describe your change clearly"
```

4. Push to your fork:

```bash
git push origin feature/your-feature-name
```

5. Open a pull request against the main branch with a clear description of what you changed and why.

Please keep your code consistent with the existing structure and include comments where the logic is not immediately obvious.

---

## Author

**Misgana Shimelis**
GitHub: [MisganaShimelis](https://github.com/MisganaShimelis)

---

## License

This project is licensed under the MIT License. You are free to use, modify, and distribute this codebase with appropriate attribution to the original author.

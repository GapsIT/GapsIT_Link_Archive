# GapsIT Link Archive

GapsIT Link Archive is a Flask web application for organizing and sharing role-specific links. It authenticates users against a separate GapsIT core authentication system and lets administrators create, update, and remove links for one or more employee positions.

## Features

- External authentication with JWT access and refresh tokens
- Position-based link filtering for regular users
- Employee profile and password management
- Admin dashboard for managing links
- Admin support for assigning links to multiple positions
- SQLite database support through SQLAlchemy
- Server-rendered HTML interface with responsive CSS

## Technology

- Python and Flask
- Flask-SQLAlchemy and SQLite
- PyJWT and Requests
- Jinja2 templates
- HTML and CSS

## Project Structure

```text
app.py           Flask routes and application entry point
auth_utils.py    Authentication and authorization decorators
config.py        Environment-based application configuration
models.py        SQLAlchemy database models
requirements.txt Python dependencies
static/css/      Stylesheets
templates/       Jinja2 HTML templates
```

## Requirements

- Python 3.9 or newer
- Access to the GapsIT core authentication API

## Local Setup

1. Clone the repository:

```bash
git clone https://github.com/GapsIT/GapsIT_Link_Archive.git
cd GapsIT_Link_Archive
```

2. Create and activate a virtual environment:

```bash
python -m venv .venv
```

Linux or macOS:

```bash
source .venv/bin/activate
```

Windows:

```bash
.venv\Scripts\activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Create a `.env` file:

```dotenv
SECRET_KEY=replace-with-a-random-secret
DEBUG=True
DATABASE_URL=sqlite:///links.db
AUTH_SYSTEM_URL=http://localhost:8000
AUTH_API_KEY=replace-with-the-core-api-key
```

5. Start the application:

```bash
python app.py
```

The application is available at `http://localhost:5000` by default.

## Configuration

| Variable | Default | Description |
| --- | --- | --- |
| `SECRET_KEY` | `dev-secret-key-change-in-production` | Flask session secret key |
| `DEBUG` | `True` | Enables Flask debug mode |
| `DATABASE_URL` | `sqlite:///links.db` | SQLAlchemy database connection URL |
| `AUTH_SYSTEM_URL` | `http://localhost:8000` | Base URL of the core authentication system |
| `AUTH_API_KEY` | `change-this-secure-key` | API key used for admin verification requests |

For production deployments, set strong secret values, disable debug mode, and use a persistent database and authentication service.

## Main Routes

| Route | Access | Description |
| --- | --- | --- |
| `/login` | Public | User login page |
| `/dashboard` | Authenticated | Links assigned to the user's position |
| `/profile` | Authenticated | Employee profile and password controls |
| `/admin` | Administrator | Link management interface |
| `/api/links` | Authenticated | Retrieve links for the current position |
| `/api/admin/links` | Administrator | Create or list archive links |
| `/api/admin/links/<id>` | Administrator | Update or delete an archive link |

## Database

The application creates its database tables automatically on startup. The default SQLite database is stored in the Flask instance directory and is ignored by Git.

## Security Notes

- Never commit real secret keys or API keys.
- Configure HTTPS and secure session settings in production.
- Restrict access to the core authentication API and database.
- Replace the development defaults before deploying publicly.

## License

No license is currently specified for this repository.

# Flask Task Manager API

A simple RESTful API built with **Flask** and **SQLAlchemy** for managing tasks (CRUD operations).

## Features
- Create, Read, Update, and Delete tasks
- SQLite database integration
- JSON-based REST API
- Designed for frontend (React / Next.js) integration

## Tech Stack
- Python 3.x
- Flask
- SQLAlchemy
- SQLite

## Endpoints
| Method | Endpoint | Description |
|--------|-----------|-------------|
| GET | `/tasks` | Get all tasks |
| GET | `/tasks/<id>` | Get a single task |
| POST | `/tasks` | Create a new task |
| PUT | `/tasks/<id>` | Update a task |
| DELETE | `/tasks/<id>` | Delete a task |

## Run Locally
```bash
git clone https://github.com/jugalsunil17/flask-task-manager-api.git
cd flask-task-manager-api
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install flask flask_sqlalchemy
python app.py

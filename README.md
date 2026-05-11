# FastAPI Task Manager API 🚀

> Production-ready REST API built with FastAPI, SQLAlchemy, and PostgreSQL. Features authentication, CRUD operations, and Docker deployment.

## Features

- ✅ **Full CRUD** for tasks (Create, Read, Update, Delete)
- 🔐 **JWT Authentication** — register/login with hashed passwords
- 📊 **PostgreSQL** database with SQLAlchemy ORM
- 🐳 **Docker** ready — one command to run
- 📚 **Auto-generated docs** — Swagger UI at `/docs`
- 🧪 **Tested** — pytest test suite included
- 📝 **Logging** — structured logs with timestamps

## Tech Stack

- **Python 3.10+**
- **FastAPI** — modern async web framework
- **SQLAlchemy 2.0** — ORM for database operations
- **PostgreSQL** — production database
- **Alembic** — database migrations
- **Pydantic** — data validation
- **Docker + Docker Compose**

## Quick Start

### 1. Clone & Setup

```bash
git clone https://github.com/klmtzz/fastapi-task-manager.git
cd fastapi-task-manager
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 2. Configure

Create `.env` file:

```env
DATABASE_URL=postgresql://user:password@localhost/taskmanager
SECRET_KEY=your-super-secret-key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

Or use SQLite for quick start:
```env
DATABASE_URL=sqlite:///./tasks.db
```

### 3. Run with Docker (recommended)

```bash
docker-compose up -d
```

Or locally:
```bash
uvicorn main:app --reload
```

### 4. Open API Docs

Go to [http://localhost:8000/docs](http://localhost:8000/docs)

## API Endpoints

### Auth

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/auth/register` | Register new user |
| POST | `/auth/login` | Login, get JWT token |

### Tasks

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/tasks` | List all tasks (paginated) |
| POST | `/tasks` | Create new task |
| GET | `/tasks/{id}` | Get task by ID |
| PUT | `/tasks/{id}` | Update task |
| DELETE | `/tasks/{id}` | Delete task |
| PATCH | `/tasks/{id}/complete` | Mark as completed |

### Example Request

```bash
# Register
curl -X POST "http://localhost:8000/auth/register" \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"secret123"}'

# Login
curl -X POST "http://localhost:8000/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"secret123"}'

# Create task
curl -X POST "http://localhost:8000/tasks" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"Build API","description":"Create REST API with FastAPI"}'
```

## Project Structure

```
fastapi-task-manager/
├── app/
│   ├── __init__.py
│   ├── main.py           # FastAPI app entry
│   ├── config.py         # Settings
│   ├── database.py       # DB connection
│   ├── models.py         # SQLAlchemy models
│   ├── schemas.py        # Pydantic schemas
│   ├── crud.py           # Database operations
│   ├── auth.py           # JWT auth logic
│   └── routers/
│       ├── __init__.py
│       ├── tasks.py      # Task endpoints
│       └── auth.py       # Auth endpoints
├── tests/
│   ├── __init__.py
│   └── test_api.py       # pytest suite
├── alembic/              # Database migrations
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

## Running Tests

```bash
pytest tests/ -v
```

## Deployment

### Docker Compose (Production)

```bash
docker-compose -f docker-compose.yml up -d
```

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DATABASE_URL` | sqlite:///./tasks.db | Database connection string |
| `SECRET_KEY` | changeme | JWT signing key |
| `ALGORITHM` | HS256 | JWT algorithm |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | 30 | Token lifetime |

## Roadmap

- [x] Basic CRUD for tasks
- [x] JWT authentication
- [x] PostgreSQL support
- [x] Docker deployment
- [x] API documentation
- [ ] Task categories/tags
- [ ] Task priorities and due dates
- [ ] File attachments
- [ ] Email notifications
- [ ] WebSocket real-time updates

## License

MIT

---

⭐ Star this repo if you find it useful!

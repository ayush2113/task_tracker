# Backend - Team Task Manager

FastAPI backend API for the task manager app.

## Setup

### Prerequisites
- Python 3.11+
- MongoDB

### Install

```bash
python -m venv venv
venv\Scripts\activate  # Windows
# OR
source venv/bin/activate  # Mac/Linux

pip install -r requirements.txt
```

### Configure

Create `.env` file:
```
MONGODB_URL=mongodb://localhost:27017/task_manager_db
SECRET_KEY=your-secret-key-min-32-chars
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
ENVIRONMENT=development
```

### Create Default Admin

Run the seed script to create admin account:

```bash
python seed_admin.py
```

This creates:
- Username: `admin`
- Password: `admin123`

### Run

```bash
python -m uvicorn app.main:app --reload
```

API runs on `http://localhost:8000`

Note: Members can signup themselves, but admins cannot. Only the default admin can be created via seeding.

## API Docs

- Swagger: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## Endpoints

**Auth**
- POST `/api/v1/auth/signup` - Register new user
- POST `/api/v1/auth/login` - Login user  
- POST `/api/v1/auth/refresh` - Refresh token

**Projects**
- GET `/api/v1/projects` - Get all user projects
- POST `/api/v1/projects` - Create project
- GET `/api/v1/projects/{id}` - Get project by id
- PUT `/api/v1/projects/{id}` - Update project
- DELETE `/api/v1/projects/{id}` - Delete project

**Tasks**
- GET `/api/v1/tasks/project/{project_id}` - Get tasks
- POST `/api/v1/tasks` - Create task
- GET `/api/v1/tasks/{id}` - Get task by id
- PUT `/api/v1/tasks/{id}` - Update task
- DELETE `/api/v1/tasks/{id}` - Delete task
- GET `/api/v1/tasks/dashboard/stats` - Get stats

## Database

Using MongoDB with Motor async driver.

Collections:
- `users` - User accounts
- `projects` - Projects
- `tasks` - Tasks

## Tech Stack

- FastAPI - Web framework
- Motor - Async MongoDB driver
- Pydantic - Data validation
- python-jose - JWT tokens
- bcrypt - Password hashing

```
DATABASE_URL=postgresql://user:password@localhost:5432/task_manager_db
SECRET_KEY=your-secret-key-change-in-production
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7
API_V1_STR=/api/v1
PROJECT_NAME=Team Task Manager
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:5173
ENVIRONMENT=development
```

## Project Structure

```
app/
├── main.py              # FastAPI application entry
├── db.py               # Database configuration
├── config.py           # App configuration
├── models/             # Database models
├── schemas/            # Pydantic schemas
├── routes/             # API routes
├── core/               # Security & dependencies
└── ...


## Deployment

This project can be deployed to:
- Railway
- Heroku
- DigitalOcean
- AWS
- Any cloud provider that supports Python/PostgreSQL

### Railway Deployment

1. Push code to GitHub
2. Connect repository to Railway
3. Add PostgreSQL addon
4. Set environment variables
5. Deploy



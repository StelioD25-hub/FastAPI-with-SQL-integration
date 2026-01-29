# FastAPI CRUD with SQLAlchemy

Backend REST API using FastAPI + SQLAlchemy + SQLite.

## Features

- CRUD operations
- SQLAlchemy ORM
- Pydantic schemas
- Dependency Injection
- Swagger documentation

## Endpoints

POST /users  
GET /users  
GET /users/{id}  
PUT /users/{id}  
DELETE /users/{id}

## Run locally

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload

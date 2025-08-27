# Docker PostgreSQL + Adminer

This project provides a simple Docker Compose setup for running a **PostgreSQL database** with **Adminer** (a lightweight web-based database management UI).

## Features
- PostgreSQL 17 database server
- Adminer web interface at [http://localhost:8080](http://localhost:8080)
- Data persisted locally in `./postgresql/data`
- Optional initialization scripts in `./postgres/initdb` (executed once on first run)

## Usage

Start the services:

```bash
docker compose up -d
```

Stop the services:

```bash
docker compose down
```

> Data is persisted in `./postgresql/data`. If you want to re-run init scripts, remove this directory and restart.

## Default Credentials

- **Postgres superuser**:  
  - Username: `app_user`  
  - Password: `secret`  
  - Database: `app_db` or leave blank

- **App user** (created by init script):  
  - Username: `myuser`  
  - Password: `mypassword`  
  - Database: `myapp`

## Project Structure
```
docker-db/
├── docker-compose.yaml       # Main compose file
├── postgresql/
│   └── data/                 # Database files (ignored in Git)
└── postgres/
    └── initdb/               # SQL scripts executed on first init
```

## Notes
- Do **not** commit `postgresql/data/` to version control (see `.gitignore`).
- Use the `initdb/` folder for schema setup, user creation, or seed data.
- For schema changes after the first run, apply SQL manually or use a migration tool.


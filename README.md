# barsclimb

A web app for ITMO climbing, organized as a monorepo with a FastAPI backend
and a web frontend.

## Run locally

Start the API and PostgreSQL database with Docker Compose:

```sh
docker compose up --build
```

Open [http://localhost:8000](http://localhost:8000) for the webpage or
[http://localhost:8000/docs](http://localhost:8000/docs) for the API docs.
The page checks the API and PostgreSQL connection at `/api/health`.

The Compose database credentials are for local development only.

## Run the API without Docker

With PostgreSQL running, install the backend dependencies and set
`DATABASE_URL` to a PostgreSQL connection URL:

```sh
python -m pip install -r backend/requirements.txt
DATABASE_URL=postgresql:///barsclimb \
  uvicorn backend.app.main:app --reload
```

The example uses local socket authentication; configure a matching PostgreSQL
role and database, or provide a connection URL for your setup.

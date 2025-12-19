# PostgreSQL Docker Container

A simple Docker Compose setup for running a PostgreSQL database.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

## Configuration

Configure the database by editing the `.env` file:

| Variable            | Description                    | Default          |
|---------------------|--------------------------------|------------------|
| `POSTGRES_USER`     | Database superuser name        | `postgres`       |
| `POSTGRES_PASSWORD` | Database superuser password    | `strong.password`|
| `POSTGRES_DB`       | Default database name          | `mydb`           |
| `POSTGRES_PORT`     | Host port to expose PostgreSQL | `5432`           |

## Usage

### Start the container

```bash
docker compose up -d
```

### Stop the container

```bash
docker compose down
```

### View logs

```bash
docker compose logs -f postgres
```

### Connect to the database

Using `psql`:

```bash
psql -h localhost -p 5432 -U postgres -d mydb
```

Or connect from inside the container:

```bash
docker exec -it postgres_db psql -U postgres -d mydb
```

## Data Persistence

Data is persisted in a Docker named volume `postgres_data`. This ensures your data survives container restarts and removals.

To completely remove the data volume:

```bash
docker compose down -v
```

## Security Notes

- Change the default password in `.env` before deploying
- Add `.env` to `.gitignore` to avoid committing sensitive credentials
- For production, consider using Docker secrets instead of environment variables

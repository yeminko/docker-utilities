# MySQL Local Container

Local MySQL 8.0 development environment using Docker.

## Quick Start

```bash
# Start MySQL container
docker compose up -d

# Check status
docker ps

# View logs
docker compose logs -f
```

## Configuration

**Setup Environment:**

```bash
# Copy template and configure your credentials
cp .env.template .env
# Edit .env with your preferred values
```

**Connection Details:**

- Host: `localhost`
- Port: `3306`
- Root Password: _configured in `.env`_
- User: _configured in `.env`_
- Password: _configured in `.env`_

**Environment Variables** (`.env.template`):

```env
MYSQL_ROOT_PASSWORD=your_root_password
MYSQL_USER=your_username # must not be 'root'
MYSQL_PASSWORD=your_password
```

## Connect to MySQL

**Using CLI:**

```bash
docker exec -it mysql-local mysql -u <your_username> -p
# Enter your password when prompted

# (or)
mysql -h localhost -P 3306 -u root -p
```

**Using Application:**

```
mysql://<your_username>:<your_password>@localhost:3306/your_database
```

## Common Commands

```bash
# Stop container
docker compose down

# Stop and remove volumes
docker compose down -v

# Restart container
docker compose restart

# View container logs
docker compose logs mysql
```

## Data Persistence

Data is persisted in the `mysql_data` Docker volume. Your databases will survive container restarts.

To completely reset:

```bash
docker compose down -v
docker compose up -d
```

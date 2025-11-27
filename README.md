# Twenty Project

This is a project using Docker for containerization and deployment.

## Project Structure

- `docker-compose.yml` - Docker configuration file
- `docker-data/` - Directory for Docker-related data
  - `uploads/` - Uploads directory for Docker services
- `.env` - Environment variables file (not included in git, see below)

## Environment Variables

The project uses a `.env` file to store environment variables. Please create your own `.env` file based on the following template:

```env
# Example environment variables
PORT=8080
DATABASE_URL=postgresql://user:password@localhost:5432/mydb
SECRET_KEY=your-secret-key-here
```

**Note:** The `.env` file is intentionally excluded from version control for security reasons. Please create your own `.env` file with the required variables for your environment.

## Setup

1. Clone the repository
2. Create your `.env` file with the necessary environment variables
3. Run `docker-compose up` to start the services

## Docker

This project uses Docker Compose for container orchestration. See `docker-compose.yml` for the service configuration.
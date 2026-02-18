# django-microservices-taskmanager

This is a Django-based microservices experiment using Docker and PostgreSQL.

## Project Structure

```text
django/
├── docker-compose.yml       # Orchestration for all services
├── .env.example             # Template for environment variables
├── .gitignore               # Git exclusion rules
├── auth_service/            # Authentication & User service
    ├── Dockerfile           # Service build rules
    ├── requirements.txt     # Python dependencies
    └── config/              # Django settings and URLs
└── task_service/            # (Future) Core task management logic
```

## Getting Started

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) with WSL2 integration enabled.

### Installation

1. Clone the repository.
2. Create your `.env` file from the template:
   ```bash
   cp .env.example .env
   ```
3. Update the `.env` file with your preferred credentials.

### Running the Project

Start the services using Docker Compose:

```bash
sudo docker compose up --build
```

The application will be accessible at [http://localhost:8000](http://localhost:8000).

## Services

| Service | Port | Description |
| :--- | :--- | :--- |
| `auth_service` | 8000 | Handles user authentication, registration, and profiles. |
| `db` | 5432 | PostgreSQL database. |

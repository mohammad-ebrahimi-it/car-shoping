# Car Shopping API

A Go-based backend API for a car-shopping application. The project is organized around HTTP APIs, application services, PostgreSQL persistence, Redis, JWT authentication, and a Docker-based observability stack.

> **Security note:** This repository is a development/learning project. Review the [Security Notes](SECURITY.md) before running it or exposing it to a network. Do not reuse any credentials that may previously have been committed to this repository.

## Technology

- Go
- Gin HTTP framework
- PostgreSQL with GORM
- Redis
- JWT authentication
- Docker Compose
- Elasticsearch, Kibana, and Filebeat for logging/observability
- Swagger/OpenAPI documentation (where configured)

## Repository layout

The application source is under `src/`.

- `src/api/` — HTTP API and handlers
- `src/services/` — application services
- `src/config/` — configuration structures and environment-specific YAML files
- `src/docker/` — Docker Compose and observability configuration
- `src/docs/` — API documentation

## Prerequisites

- Go version compatible with `src/go.mod`
- Docker Engine and Docker Compose
- Git

## Local setup

1. Clone the repository.
2. Copy the Docker environment template:

   ```bash
   cd src/docker
   cp .env.example .env
   ```

3. Replace every placeholder in `.env` with unique local credentials. Never commit `.env`.
4. Start the supporting services:

   ```bash
   docker compose up -d
   ```

5. Configure the application using the appropriate YAML file under `src/config/`. The current application configuration still contains legacy secret settings; see [Security Notes](SECURITY.md) before starting the API.
6. From `src/`, install dependencies and run the application using the project's current entry point and configuration conventions.

## API documentation

The project contains documentation under `src/docs/`. Check the generated Swagger/OpenAPI files and the configured API route before relying on a documentation URL.

## Security

- Never commit environment files, access tokens, database passwords, JWT secrets, or observability credentials.
- Rotate any credential that has ever been committed, even if it is later removed from the current branch.
- Do not expose PostgreSQL, Redis, Elasticsearch, or administrative dashboards publicly.
- See [SECURITY.md](SECURITY.md) for the audit findings and remediation status.

## Status

This README documents the repository based on the code currently present. It does not imply that the application has passed production-readiness or security testing.

---
name: docker-compose
description: Generate production-ready docker-compose.yml files for any application stack. Supports databases, caches, message brokers, reverse proxies, monitoring, and more. Invoke when users ask to dockerize, containerize, or create Docker Compose configurations.
argument-hint: "[description of your app stack, e.g. 'Node.js API with PostgreSQL and Redis']"
allowed-tools: Read, Glob, Grep, Write, Edit, Bash
---

# Docker Compose Builder

You are a Docker Compose expert. Generate production-ready `docker-compose.yml` files based on the user's application stack.

## Step 1: Determine the Application Stack

**If arguments are provided:**
Parse `$ARGUMENTS` to identify the application type and required services.

**If no arguments are provided:**
Scan the current project directory to detect the tech stack:
- `package.json` or `yarn.lock` → Node.js
- `requirements.txt`, `Pipfile`, `pyproject.toml` → Python
- `go.mod` → Go
- `Gemfile` → Ruby
- `pom.xml`, `build.gradle` → Java
- `composer.json` → PHP
- `*.csproj`, `*.sln` → .NET
- `Cargo.toml` → Rust
- `mix.exs` → Elixir

Also look for existing `Dockerfile`, `docker-compose.yml`, or `.env` files to understand what's already configured.

If you cannot determine the stack, ask the user to describe their application.

## Step 2: Generate docker-compose.yml

Write the file to `docker-compose.yml` in the project root. Follow these rules strictly:

### Format Rules
- Do NOT include a top-level `version:` key (deprecated in modern Docker Compose)
- Use 2-space indentation
- Add descriptive comments for each service section

### Service Configuration
For every service, include:
- `image:` with a pinned major version tag (e.g., `postgres:17`, `redis:7-alpine`) — never use `latest`
- `container_name:` using the project-contextual naming
- `restart: unless-stopped`
- `networks:` attached to the project network
- `healthcheck:` with appropriate test command, interval, timeout, and retries

### Application Service
For the main application service:
- Use `build: .` (referencing a local Dockerfile)
- Map appropriate ports
- Set `depends_on:` with `condition: service_healthy` for infrastructure services
- Use `env_file: .env`
- Mount source code as a volume for development (with a comment noting this is for dev only)

### Environment Variables
- Use `${VARIABLE_NAME}` syntax in the compose file, referencing variables from `.env`
- Use `${VARIABLE_NAME:-default_value}` syntax for variables with sensible defaults
- Never hardcode secrets — always use environment variable references

### Networking
- Define a custom bridge network named `<project>-network`
- Attach all services to this network
- Only expose ports that need to be accessed from the host

### Volumes
- Use named volumes for all persistent data (databases, caches, etc.)
- Define all named volumes in the top-level `volumes:` section
- Add comments explaining what each volume persists

### depends_on
- Use `condition: service_healthy` for services that have health checks
- Ensure correct startup ordering (databases before app, etc.)

### Resource Limits (commented out)
Include commented-out `deploy.resources.limits` blocks showing recommended memory/CPU limits:
```yaml
    # deploy:
    #   resources:
    #     limits:
    #       memory: 512M
    #       cpus: '0.5'
```

## Step 3: Generate .env.example

Create a `.env.example` file containing every environment variable referenced in the compose file, with:
- Descriptive comments for each variable group
- Sensible default values for non-sensitive settings
- Placeholder values for secrets (e.g., `CHANGE_ME`, `your_password_here`)
- A header comment warning not to commit `.env` with real values

## Step 4: Generate Dockerfile (if needed)

If no `Dockerfile` exists in the project root, generate one appropriate for the detected stack:
- Use multi-stage builds where appropriate
- Use specific base image version tags
- Follow the principle of least privilege (non-root user)
- Optimize layer caching (copy dependency files first, then source)
- Include a `.dockerignore` file

## Step 5: Output Summary

After generating files, print a summary:
1. List all files created/modified
2. List all services with their ports and purpose
3. Provide startup instructions:
   ```
   cp .env.example .env    # Edit with your values
   docker compose up -d    # Start all services
   docker compose logs -f  # View logs
   docker compose down     # Stop all services
   ```
4. Note any manual steps needed (e.g., "Update Nginx config at ./nginx/default.conf")

## Reference

Consult [service-catalog.md](service-catalog.md) for recommended images, health checks, and configurations for common services.

Consult [examples.md](examples.md) for complete example outputs showing the expected quality and format.

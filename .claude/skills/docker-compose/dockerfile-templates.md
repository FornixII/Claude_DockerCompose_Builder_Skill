# Dockerfile Templates

Use these patterns when generating Dockerfiles for application services. All templates follow best practices: multi-stage builds, non-root users, optimized layer caching, and proper signal handling.

---

## Node.js

```dockerfile
# ── Build stage ──────────────────────────────────────────────
FROM node:22-alpine AS build

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# ── Production stage ─────────────────────────────────────────
FROM node:22-alpine

RUN apk add --no-cache tini
WORKDIR /app

COPY --from=build /app/package*.json ./
RUN npm ci --omit=dev

COPY --from=build /app/dist ./dist

RUN addgroup -g 1001 appgroup && \
    adduser -u 1001 -G appgroup -D appuser
USER appuser

EXPOSE 3000
ENTRYPOINT ["tini", "--"]
CMD ["node", "dist/index.js"]
```

**Notes:** Use `tini` for proper signal handling. Copy dependency files first, then source for layer caching. The `--omit=dev` flag excludes devDependencies in the production image.

### .dockerignore
```
node_modules
npm-debug.log
.git
.env
.env.*
dist
Dockerfile
docker-compose*.yml
.dockerignore
```

---

## Python (Django / FastAPI / Flask)

```dockerfile
# ── Build stage ──────────────────────────────────────────────
FROM python:3.13-slim AS build

WORKDIR /app
RUN pip install --no-cache-dir --upgrade pip

COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# ── Production stage ─────────────────────────────────────────
FROM python:3.13-slim

WORKDIR /app
COPY --from=build /install /usr/local

COPY . .

RUN groupadd -g 1001 appgroup && \
    useradd -u 1001 -g appgroup -m appuser
USER appuser

EXPOSE 8000

# Django
# CMD ["gunicorn", "config.wsgi:application", "--bind", "0.0.0.0:8000", "--workers", "3"]

# FastAPI
# CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]

# Flask
# CMD ["gunicorn", "app:create_app()", "--bind", "0.0.0.0:8000", "--workers", "3"]
```

**Notes:** Use `--prefix=/install` to isolate pip packages for clean multi-stage copy. Adjust the CMD for the specific framework.

### .dockerignore
```
__pycache__
*.pyc
.git
.env
.env.*
.venv
venv
Dockerfile
docker-compose*.yml
.dockerignore
```

---

## Go

```dockerfile
# ── Build stage ──────────────────────────────────────────────
FROM golang:1.23-alpine AS build

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /server ./cmd/server

# ── Production stage ─────────────────────────────────────────
FROM alpine:3.20

RUN apk add --no-cache ca-certificates tzdata
WORKDIR /app

COPY --from=build /server .

RUN addgroup -g 1001 appgroup && \
    adduser -u 1001 -G appgroup -D appuser
USER appuser

EXPOSE 8080
CMD ["./server"]
```

**Notes:** Go compiles to a static binary — the production image only needs `ca-certificates` (for HTTPS) and `tzdata` (for time zones). Use `scratch` instead of `alpine` for an even smaller image if no shell access is needed.

### .dockerignore
```
.git
.env
.env.*
Dockerfile
docker-compose*.yml
.dockerignore
*.test
```

---

## Java (Spring Boot — Maven)

```dockerfile
# ── Build stage ──────────────────────────────────────────────
FROM eclipse-temurin:21-jdk-alpine AS build

WORKDIR /app
COPY pom.xml mvnw ./
COPY .mvn .mvn
RUN ./mvnw dependency:resolve

COPY src ./src
RUN ./mvnw package -DskipTests -q

# ── Production stage ─────────────────────────────────────────
FROM eclipse-temurin:21-jre-alpine

WORKDIR /app
COPY --from=build /app/target/*.jar app.jar

RUN addgroup -g 1001 appgroup && \
    adduser -u 1001 -G appgroup -D appuser
USER appuser

EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

**Notes:** Use JRE (not JDK) in production. Copy `pom.xml` and download dependencies first for layer caching. For Gradle, replace with `build.gradle` + `gradlew`.

### .dockerignore
```
.git
.env
target
build
Dockerfile
docker-compose*.yml
.dockerignore
```

---

## Ruby (Rails)

```dockerfile
# ── Build stage ──────────────────────────────────────────────
FROM ruby:3.3-slim AS build

RUN apt-get update -qq && \
    apt-get install -y build-essential libpq-dev && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY Gemfile Gemfile.lock ./
RUN bundle config set --local without 'development test' && \
    bundle install --jobs 4

COPY . .
RUN bundle exec rake assets:precompile SECRET_KEY_BASE=placeholder

# ── Production stage ─────────────────────────────────────────
FROM ruby:3.3-slim

RUN apt-get update -qq && \
    apt-get install -y libpq-dev && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY --from=build /usr/local/bundle /usr/local/bundle
COPY --from=build /app .

RUN groupadd -g 1001 appgroup && \
    useradd -u 1001 -g appgroup -m appuser && \
    chown -R appuser:appgroup /app
USER appuser

EXPOSE 3000
CMD ["bundle", "exec", "puma", "-C", "config/puma.rb"]
```

### .dockerignore
```
.git
.env
log/*
tmp/*
node_modules
Dockerfile
docker-compose*.yml
.dockerignore
```

---

## PHP (Laravel + Nginx)

```dockerfile
# ── Build stage ──────────────────────────────────────────────
FROM composer:2 AS deps
WORKDIR /app
COPY composer.json composer.lock ./
RUN composer install --no-dev --no-scripts --prefer-dist

# ── Production stage ─────────────────────────────────────────
FROM php:8.3-fpm-alpine

RUN docker-php-ext-install pdo pdo_mysql opcache

WORKDIR /app
COPY --from=deps /app/vendor ./vendor
COPY . .

RUN chown -R www-data:www-data storage bootstrap/cache

EXPOSE 9000
CMD ["php-fpm"]
```

**Notes:** PHP-FPM runs behind Nginx. Add the Nginx service from `service-catalog.md` with a config that proxies to `app:9000`. Install additional extensions as needed (`gd`, `redis`, `zip`, etc.).

### .dockerignore
```
.git
.env
vendor
node_modules
storage/logs/*
Dockerfile
docker-compose*.yml
.dockerignore
```

---

## .NET (ASP.NET Core)

```dockerfile
# ── Build stage ──────────────────────────────────────────────
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build

WORKDIR /app
COPY *.csproj ./
RUN dotnet restore

COPY . .
RUN dotnet publish -c Release -o /out

# ── Production stage ─────────────────────────────────────────
FROM mcr.microsoft.com/dotnet/aspnet:9.0

WORKDIR /app
COPY --from=build /out .

RUN groupadd -g 1001 appgroup && \
    useradd -u 1001 -g appgroup -m appuser
USER appuser

EXPOSE 8080
CMD ["dotnet", "App.dll"]
```

### .dockerignore
```
.git
.env
bin/
obj/
Dockerfile
docker-compose*.yml
.dockerignore
```

---

## Rust

```dockerfile
# ── Build stage ──────────────────────────────────────────────
FROM rust:1.82-alpine AS build

RUN apk add --no-cache musl-dev

WORKDIR /app
COPY Cargo.toml Cargo.lock ./
RUN mkdir src && echo "fn main() {}" > src/main.rs && \
    cargo build --release && \
    rm -rf src

COPY . .
RUN touch src/main.rs && cargo build --release

# ── Production stage ─────────────────────────────────────────
FROM alpine:3.20

RUN apk add --no-cache ca-certificates
WORKDIR /app

COPY --from=build /app/target/release/app .

RUN addgroup -g 1001 appgroup && \
    adduser -u 1001 -G appgroup -D appuser
USER appuser

EXPOSE 8080
CMD ["./app"]
```

**Notes:** The dummy `src/main.rs` trick caches dependency compilation. Replace the binary name `app` with your actual crate name. Rust produces static binaries with musl — `scratch` can be used instead of `alpine`.

### .dockerignore
```
.git
.env
target
Dockerfile
docker-compose*.yml
.dockerignore
```

---

## Elixir (Phoenix)

```dockerfile
# ── Build stage ──────────────────────────────────────────────
FROM elixir:1.17-alpine AS build

RUN apk add --no-cache build-base git
ENV MIX_ENV=prod

WORKDIR /app
RUN mix local.hex --force && mix local.rebar --force

COPY mix.exs mix.lock ./
RUN mix deps.get --only prod && mix deps.compile

COPY config config
COPY lib lib
COPY priv priv
COPY assets assets

RUN mix assets.deploy && mix release

# ── Production stage ─────────────────────────────────────────
FROM alpine:3.20

RUN apk add --no-cache libstdc++ openssl ncurses-libs
WORKDIR /app

COPY --from=build /app/_build/prod/rel/app ./

RUN addgroup -g 1001 appgroup && \
    adduser -u 1001 -G appgroup -D appuser && \
    chown -R appuser:appgroup /app
USER appuser

EXPOSE 4000
ENV PHX_HOST=localhost
CMD ["bin/app", "start"]
```

**Notes:** Replace `app` with your OTP application name. Elixir releases bundle the Erlang runtime, so the production image only needs system libraries. Set `SECRET_KEY_BASE` and `DATABASE_URL` via environment variables.

### .dockerignore
```
.git
.env
_build
deps
node_modules
Dockerfile
docker-compose*.yml
.dockerignore
```

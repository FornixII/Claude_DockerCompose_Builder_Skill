# Example Outputs

These examples demonstrate the expected quality and format of generated Docker Compose configurations. Use them as templates when generating output.

---

## Example 1: Node.js + PostgreSQL + Redis + Nginx

**User input:** `/docker-compose Node.js Express API with PostgreSQL, Redis for caching, and Nginx reverse proxy`

### docker-compose.yml
```yaml
# Docker Compose configuration for Node.js Express API
# Services: app, postgres, redis, nginx

services:
  # ── Application ──────────────────────────────────────────────
  app:
    build: .
    container_name: myapp-api
    restart: unless-stopped
    env_file: .env
    ports:
      - "${APP_PORT:-3000}:3000"
    volumes:
      - .:/app          # Dev only — remove in production
      - /app/node_modules
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:3000/health || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - app-network
    # deploy:
    #   resources:
    #     limits:
    #       memory: 512M
    #       cpus: '1.0'

  # ── Database ─────────────────────────────────────────────────
  postgres:
    image: postgres:17-alpine
    container_name: myapp-postgres
    restart: unless-stopped
    ports:
      - "${POSTGRES_PORT:-5432}:5432"
    environment:
      POSTGRES_DB: ${POSTGRES_DB:-myapp}
      POSTGRES_USER: ${POSTGRES_USER:-postgres}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?Set POSTGRES_PASSWORD in .env}
    volumes:
      - postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-postgres}"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - app-network
    # deploy:
    #   resources:
    #     limits:
    #       memory: 256M
    #       cpus: '0.5'

  # ── Cache ────────────────────────────────────────────────────
  redis:
    image: redis:7-alpine
    container_name: myapp-redis
    restart: unless-stopped
    ports:
      - "${REDIS_PORT:-6379}:6379"
    command: redis-server --requirepass ${REDIS_PASSWORD:-redis}
    volumes:
      - redis-data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "${REDIS_PASSWORD:-redis}", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - app-network
    # deploy:
    #   resources:
    #     limits:
    #       memory: 128M
    #       cpus: '0.25'

  # ── Reverse Proxy ───────────────────────────────────────────
  nginx:
    image: nginx:1-alpine
    container_name: myapp-nginx
    restart: unless-stopped
    ports:
      - "${NGINX_HTTP_PORT:-80}:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      app:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost/ || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 3
    networks:
      - app-network

# ── Volumes ──────────────────────────────────────────────────
volumes:
  postgres-data:    # PostgreSQL persistent data
  redis-data:       # Redis persistent data

# ── Networks ─────────────────────────────────────────────────
networks:
  app-network:
    driver: bridge
```

### .env.example
```bash
# ─── Application ────────────────────────────────────────────
# WARNING: Do not commit this file with real values. Copy to .env and edit.
APP_PORT=3000
NODE_ENV=development

# ─── PostgreSQL ─────────────────────────────────────────────
POSTGRES_DB=myapp
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_password_here
POSTGRES_PORT=5432

# Database connection string for the application
DATABASE_URL=postgresql://postgres:your_password_here@postgres:5432/myapp

# ─── Redis ──────────────────────────────────────────────────
REDIS_PASSWORD=your_redis_password_here
REDIS_PORT=6379
REDIS_URL=redis://:your_redis_password_here@redis:6379

# ─── Nginx ──────────────────────────────────────────────────
NGINX_HTTP_PORT=80
```

---

## Example 2: Python Django + MySQL + Celery + RabbitMQ

**User input:** `/docker-compose Python Django app with MySQL, Celery workers, and RabbitMQ`

### docker-compose.yml
```yaml
# Docker Compose configuration for Django application
# Services: web, celery-worker, celery-beat, mysql, rabbitmq

services:
  # ── Web Application ─────────────────────────────────────────
  web:
    build: .
    container_name: django-web
    restart: unless-stopped
    command: gunicorn config.wsgi:application --bind 0.0.0.0:8000
    env_file: .env
    ports:
      - "${APP_PORT:-8000}:8000"
    volumes:
      - .:/app          # Dev only — remove in production
      - static-data:/app/staticfiles
    depends_on:
      mysql:
        condition: service_healthy
      rabbitmq:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:8000/health/ || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - app-network

  # ── Celery Worker ───────────────────────────────────────────
  celery-worker:
    build: .
    container_name: django-celery-worker
    restart: unless-stopped
    command: celery -A config worker -l info --concurrency=${CELERY_CONCURRENCY:-2}
    env_file: .env
    depends_on:
      mysql:
        condition: service_healthy
      rabbitmq:
        condition: service_healthy
    networks:
      - app-network

  # ── Celery Beat (Scheduler) ────────────────────────────────
  celery-beat:
    build: .
    container_name: django-celery-beat
    restart: unless-stopped
    command: celery -A config beat -l info --scheduler django_celery_beat.schedulers:DatabaseScheduler
    env_file: .env
    depends_on:
      mysql:
        condition: service_healthy
      rabbitmq:
        condition: service_healthy
    networks:
      - app-network

  # ── Database ─────────────────────────────────────────────────
  mysql:
    image: mysql:8.4
    container_name: django-mysql
    restart: unless-stopped
    ports:
      - "${MYSQL_PORT:-3306}:3306"
    environment:
      MYSQL_DATABASE: ${MYSQL_DATABASE:-django}
      MYSQL_USER: ${MYSQL_USER:-django}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD:?Set MYSQL_PASSWORD in .env}
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:?Set MYSQL_ROOT_PASSWORD in .env}
    volumes:
      - mysql-data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - app-network

  # ── Message Broker ──────────────────────────────────────────
  rabbitmq:
    image: rabbitmq:4-management-alpine
    container_name: django-rabbitmq
    restart: unless-stopped
    ports:
      - "${RABBITMQ_PORT:-5672}:5672"
      - "${RABBITMQ_MGMT_PORT:-15672}:15672"
    environment:
      RABBITMQ_DEFAULT_USER: ${RABBITMQ_USER:-guest}
      RABBITMQ_DEFAULT_PASS: ${RABBITMQ_PASSWORD:-guest}
    volumes:
      - rabbitmq-data:/var/lib/rabbitmq
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "check_running"]
      interval: 15s
      timeout: 10s
      retries: 5
    networks:
      - app-network

# ── Volumes ──────────────────────────────────────────────────
volumes:
  mysql-data:       # MySQL persistent data
  rabbitmq-data:    # RabbitMQ persistent data
  static-data:      # Django static files

# ── Networks ─────────────────────────────────────────────────
networks:
  app-network:
    driver: bridge
```

---

## Example 3: Monitoring Stack (Prometheus + Grafana)

**User input:** `/docker-compose monitoring stack with Prometheus and Grafana`

### docker-compose.yml
```yaml
# Docker Compose configuration for monitoring stack
# Services: prometheus, grafana

services:
  # ── Metrics Collection ──────────────────────────────────────
  prometheus:
    image: prom/prometheus:v3
    container_name: monitoring-prometheus
    restart: unless-stopped
    ports:
      - "${PROMETHEUS_PORT:-9090}:9090"
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./prometheus/rules:/etc/prometheus/rules:ro
      - prometheus-data:/prometheus
    command:
      - "--config.file=/etc/prometheus/prometheus.yml"
      - "--storage.tsdb.retention.time=${PROMETHEUS_RETENTION:-15d}"
      - "--web.enable-lifecycle"
    healthcheck:
      test: ["CMD-SHELL", "wget --spider http://localhost:9090/-/healthy || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 3
    networks:
      - monitoring-network

  # ── Dashboards ──────────────────────────────────────────────
  grafana:
    image: grafana/grafana:11
    container_name: monitoring-grafana
    restart: unless-stopped
    ports:
      - "${GRAFANA_PORT:-3000}:3000"
    environment:
      GF_SECURITY_ADMIN_USER: ${GRAFANA_USER:-admin}
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_PASSWORD:?Set GRAFANA_PASSWORD in .env}
      GF_USERS_ALLOW_SIGN_UP: "false"
    volumes:
      - grafana-data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
    depends_on:
      prometheus:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:3000/api/health || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 3
    networks:
      - monitoring-network

# ── Volumes ──────────────────────────────────────────────────
volumes:
  prometheus-data:  # Prometheus time-series data
  grafana-data:     # Grafana dashboards and config

# ── Networks ─────────────────────────────────────────────────
networks:
  monitoring-network:
    driver: bridge
```

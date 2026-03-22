# Docker Compose Builder Skill

This repository contains a Claude Code custom skill for generating production-ready Docker Compose configurations.

## Structure

- `.claude/skills/docker-compose/SKILL.md` — Main skill definition
- `.claude/skills/docker-compose/service-catalog.md` — Reference configs for 20+ services
- `.claude/skills/docker-compose/examples.md` — Example outputs demonstrating expected quality
- `.claude/skills/docker-compose/dockerfile-templates.md` — Multi-stage Dockerfile templates for 9 languages

## Installation

Copy the `.claude/skills/docker-compose/` directory into your project's `.claude/skills/` or into `~/.claude/skills/` for global availability.

## Usage

```
/docker-compose Node.js app with PostgreSQL and Redis
/docker-compose Python FastAPI with MongoDB and Nginx
/docker-compose          # Auto-detects stack from project files
```

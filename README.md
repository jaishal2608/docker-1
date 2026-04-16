# Docker Environment Variables Setup

## What was done
- Removed hardcoded secrets from docker-compose.yml
- Used env_file for server
- Added .env.example
- Protected .env using .gitignore

## How to run
1. Create server/.env from .env.example
2. Run:
   docker-compose up --build

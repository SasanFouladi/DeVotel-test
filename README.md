# Devotel Job Offer Transformer

A NestJS application that fetches job offers from multiple providers, transforms them into a unified format, and stores them in PostgreSQL.

## Quick Start

### Prerequisites
- Docker & Docker Compose
- Node.js 22+ (for local development)

### 1. Setup Environment
```bash
# Copy and configure environment variables
cp .env.example .env
# Edit .env with your database credentials
```

### 2. Run with Docker
```bash
# Start all services
docker compose --profile all up -d --build

# Run database migrations
docker compose run --rm npm run db:migrate
```

### 3. Access the Application
- **API**: http://localhost:3000
- **Swagger Docs**: http://localhost:3000/docs
- **Postman Collection**: `./docs/postman/Devotel_Assessment_test.postman_collection.json`

## Key Features

- **Job Fetching**: Automated cron job fetches jobs from multiple providers
- **Data Transformation**: Converts provider-specific formats to unified structure
- **REST API**: Full CRUD operations for job offers with pagination
- **Database**: PostgreSQL with Sequelize ORM
- **Testing**: Unit and E2E tests with Jest

## Project Structure

```
src/
├── modules/
│   ├── job-fetching/     # Job fetching from external APIs
│   └── job-offers/       # Job offer management API
├── lib/                  # Shared utilities, base classes
└── config/               # Configuration and database setup
```

## Development

```bash
# Install dependencies
npm install

# Development mode
npm run start:dev

# Run tests
npm run test
npm run test:e2e

# Code quality
npm run lint
npm run format
```

## Environment Variables

Required in `.env`:
- `DB_HOST`, `DB_USER`, `DB_PASS`, `DB_NAME`
- `JOB_FETCHING_CRON_EXPRESSION` (default: every minute)

## Adding New Job Providers

1. Create provider class implementing `JobProviderInterface`
2. Add to `job-fetching.module.ts`
3. Configure in `job-providers.config.ts`

## Database Schema

- `job_offers`: Job offer data
- `job_fetch_batches`: Fetch operation tracking
- `failed_imported_jobs`: Failed import logging

See `./docs/db/devotel-db-design.png` for ERD diagram.
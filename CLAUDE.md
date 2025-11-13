# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

Shlink is a PHP-based self-hosted URL shortener that provides both a REST API and CLI interface. It's built using:

- **PHP 8.4+** with strict typing throughout
- **Mezzio** (formerly Expressive) framework for web application structure
- **Doctrine ORM** for database abstraction (supports MySQL, MariaDB, PostgreSQL, MS SQL, SQLite)
- **Laminas** components for dependency injection and configuration
- **RoadRunner** as the primary application server (with nginx+php-fpm fallback)

## Development Environment

### Docker Setup

All development dependencies are containerized. The only requirements are Docker and Docker Compose.

**Initial Setup**:
```bash
# Copy development config
cp config/params/shlink_dev_env.php.dist config/params/shlink_dev_env.php

# Start containers (first run downloads images and installs dependencies)
docker compose up

# Create database schema
./indocker bin/cli db:create
./indocker bin/cli db:migrate

# Generate first API key
./indocker bin/cli api-key:generate
```

**Services Available**:
- Port `8800`: RoadRunner server (primary)
- Port `8000`: nginx + php-fpm (alternative)
- Port `8005`: Swagger UI for API testing
- Databases: MySQL (3307), PostgreSQL (5434), MariaDB (3308), MS SQL (1433)
- Additional: Redis, RabbitMQ, Mercure, Matomo

**Helper Script**: `./indocker` executes commands inside the `shlink_roadrunner` container:
```bash
./indocker <command>  # Runs command in container
./indocker bin/cli    # Access CLI commands
```

## Testing

The project has comprehensive test coverage across multiple layers:

### Unit Tests
Test individual components with mocked dependencies:
```bash
./indocker composer test:unit                    # Run all unit tests
./indocker composer test:unit:pretty             # With HTML coverage report
```

### Database Integration Tests
Test repositories and database interactions against real databases:
```bash
./indocker composer test:db                      # All databases in parallel
./indocker composer test:db:postgres             # Single database engine
./indocker composer test:db:mysql                # Available: sqlite, mysql, maria, postgres, mssql
```

### API E2E Tests
Test REST endpoints with RoadRunner (uses Postgres):
```bash
./indocker composer test:api                     # Run API tests
./indocker composer test:api:pretty              # With HTML coverage report
```

Logs are dumped to `data/log/api-tests/` (including `shlink.log` and `access.log`) when tests fail.

### CLI E2E Tests
Test console commands (uses MariaDB):
```bash
./indocker composer test:cli                     # Run CLI tests
./indocker composer test:cli:pretty              # With HTML coverage report
```

### Complete CI Suite
```bash
./indocker composer ci                           # Run all checks in parallel
```

This runs: code style checks, static analysis, OpenAPI validation, and all test suites.

## Code Quality

### Linting and Static Analysis
```bash
./indocker composer cs                           # Check coding standards
./indocker composer cs:fix                       # Auto-fix coding standards
./indocker composer stan                         # Run PHPStan static analysis
```

### OpenAPI Specification
```bash
./indocker composer openapi:validate             # Validate Swagger spec
./indocker composer openapi:inline               # Generate inlined spec
```

## Architecture

### Modular Structure

The application uses **modular architecture** with Laminas config aggregation. Each module is self-contained:

```
module/
├── CLI/          # Console commands and CLI interface
├── Core/         # Domain logic, entities, business rules
└── Rest/         # REST API endpoints and middleware
```

Each module contains:
- `src/` - Source code (PSR-4: `Shlinkio\Shlink\{Module}\`)
- `test/` - Unit tests (PSR-4: `ShlinkioTest\Shlink\{Module}\`)
- `test-db/` - Database integration tests (PSR-4: `ShlinkioDbTest\Shlink\{Module}\`)
- `test-api/` or `test-cli/` - E2E tests
- `ConfigProvider.php` - Module configuration provider

### Core Module Organization

Key domain areas in `module/Core/src/`:

- **ShortUrl/** - Short URL creation, management, resolution
- **Visit/** - Visit tracking, analytics, statistics
- **Domain/** - Multi-domain support
- **Tag/** - Short URL tagging and organization
- **RedirectRule/** - Conditional redirect logic
- **Geolocation/** - IP geolocation (GeoLite2 integration)
- **EventDispatcher/** - Async event handling (RabbitMQ support)
- **Matomo/** - Analytics integration
- **Repository/** - Database query layer (excluded from unit test coverage)
- **Action/** - HTTP request handlers
- **Config/** - Application configuration and env vars
- **Model/** - DTOs and value objects
- **Util/** - Shared utilities

### REST Module

`module/Rest/src/`:
- **Action/** - REST endpoint handlers
- **Middleware/** - Request/response middleware
- **ApiKey/** - API key management
- **Service/** - Business logic for REST operations

### CLI Module

`module/CLI/src/`:
- **Command/** - Symfony Console commands
- **ApiKey/** - API key CLI commands
- **RedirectRule/** - Redirect rule management commands

### Configuration System

Configuration is aggregated in `config/config.php`:

1. Framework config providers (Mezzio, Diactoros, etc.)
2. Shlink module config providers (Core, CLI, Rest)
3. Global config from `config/autoload/*.global.php`
4. Test-specific config (only in test environment)
5. Routes config (loaded last)
6. Post-processors for path prefixing and URL processing

Cached in `data/cache/app_config.php`.

### Entry Points

- **Web**: `public/index.php` (nginx), `bin/roadrunner-worker.php` (RoadRunner), `bin/frankenphp-worker.php` (FrankenPHP)
- **CLI**: `bin/cli` - Symfony Console application
- **Doctrine**: `bin/doctrine` - Doctrine CLI tools

### Data Directory

`data/` is the only writable location at runtime:
- `cache/` - Application and config cache
- `locks/` - Symfony lock files
- `log/` - Application logs
- `proxies/` - Doctrine proxy classes
- `database.sqlite` - SQLite database file (if used)
- `GeoLite2-City.mmdb` - GeoLite2 database (if configured)

## Common Development Tasks

### Running CLI Commands

All CLI commands are available via `bin/cli`:
```bash
./indocker bin/cli                               # List all commands
./indocker bin/cli <command> --help              # Command help
./indocker bin/cli short-url:generate            # Example: generate short URL
./indocker bin/cli visit:locate                  # Example: geolocate visits
./indocker bin/cli db:migrate                    # Run database migrations
```

### Database Operations

```bash
./indocker bin/cli db:create                     # Create database schema
./indocker bin/cli db:migrate                    # Run migrations
./indocker vendor/bin/doctrine                   # Doctrine CLI tools
```

### Cleaning Development Environment

```bash
./indocker composer clean:dev                    # Remove SQLite DB and generated config
```

## Important Notes

### Test Coverage Philosophy

- **Unit tests**: High coverage (~95%+) for all code except repositories
- **Repository exclusions**: Database layer tested via integration tests instead
- **Specification pattern**: `Spec/` directories also excluded (tested via repositories)
- **Visit listeners**: Event listeners in `module/Core/src/Visit/Listener/` are excluded

### Database Testing Strategy

Database tests run in parallel against all supported engines. Each database uses a separate container and can be run independently. This ensures compatibility across database vendors.

### API Testing Logs

When API tests fail, check `data/log/api-tests/` for detailed application logs. The app runs in a separate process, so logs are the primary debugging tool.

### Configuration Customization

`config/params/shlink_dev_env.php` is gitignored and can be customized freely (e.g., adding GeoLite license keys, changing default domains).

### Pull Request Requirements

Before creating a PR:
1. Open an issue first to discuss the change
2. Base branch: `develop`, target: `develop`
3. All CI checks must pass (`./indocker composer ci`)
4. Follow existing code patterns and module structure

### Architectural Decision Records

See `docs/adr/` for documented architectural decisions explaining why certain approaches were chosen.

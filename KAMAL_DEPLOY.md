# Kamal Deployment Guide for Shlink

This guide will help you deploy Shlink to your server using [Kamal](https://kamal-deploy.org).

## Prerequisites

1. **Kamal installed locally**:
   ```bash
   gem install kamal
   ```

2. **Docker installed on your server**:
   ```bash
   # Kamal can install Docker for you
   kamal server bootstrap
   ```

3. **A server with**:
   - Ubuntu 20.04+ or similar Linux distribution
   - At least 1GB RAM (2GB+ recommended)
   - Root or sudo access
   - SSH access configured

4. **Domain name** pointing to your server's IP address

5. **Container registry** (one of):
   - GitHub Container Registry (ghcr.io) - Free for public repos
   - Docker Hub
   - DigitalOcean Container Registry
   - AWS ECR
   - Google Container Registry

## Initial Setup

### 1. Configure Deployment

Edit `config/deploy.yml` and update:

```yaml
# Change these values:
image: your-registry/shlink  # e.g., ghcr.io/yourusername/shlink
servers:
  web:
    hosts:
      - YOUR_SERVER_IP_OR_HOSTNAME
    labels:
      traefik.http.routers.shlink.rule: Host(`YOUR_DOMAIN`)
registry:
  server: YOUR_REGISTRY_SERVER  # e.g., ghcr.io
  username: YOUR_REGISTRY_USERNAME
traefik:
  args:
    certificatesresolvers.letsencrypt.acme.email: "YOUR_EMAIL"
accessories:
  postgres:
    host: YOUR_SERVER_IP_OR_HOSTNAME
env:
  clear:
    DEFAULT_DOMAIN: YOUR_DOMAIN  # e.g., short.example.com
```

### 2. Set Up Environment Variables

Copy the example environment file and configure secrets:

```bash
cp .env.kamal.example .env
```

Edit `.env` and set your values:
- `KAMAL_REGISTRY_PASSWORD`: Your container registry password/token
- `POSTGRES_PASSWORD`: Strong database password
- `DB_PASSWORD`: Same as POSTGRES_PASSWORD
- `GEOLITE_LICENSE_KEY`: (Optional) MaxMind license key for geolocation
- `INITIAL_API_KEY`: (Optional) Your first API key

**Important**: Never commit `.env` to version control!

### 3. Configure SSH Access

Ensure you can SSH into your server:

```bash
ssh deploy@YOUR_SERVER_IP
```

If using a non-standard SSH configuration, update the `ssh` section in `config/deploy.yml`.

### 4. Set Up Your Server

Bootstrap your server (installs Docker and sets up directories):

```bash
kamal server bootstrap
```

### 5. Create Environment Secrets

Kamal will prompt you to set up secrets on first deploy, or you can set them manually:

```bash
# This pushes your .env secrets to the server
kamal env push
```

## Deploying Shlink

### First Deployment

Deploy all services (Traefik, PostgreSQL, Redis, and Shlink):

```bash
kamal deploy
```

This will:
1. Build your Docker image
2. Push it to your registry
3. Start Traefik (reverse proxy with SSL)
4. Start PostgreSQL database
5. Start Redis cache (optional)
6. Start Shlink application
7. Run database migrations
8. Request SSL certificates from Let's Encrypt

**Note**: First deployment may take 5-10 minutes.

### Subsequent Deployments

For updates after the initial deployment:

```bash
kamal deploy
```

Kamal performs zero-downtime deployments by:
1. Starting new containers with updated code
2. Running health checks
3. Switching traffic to new containers
4. Stopping old containers

## Managing Your Deployment

### Common Commands

```bash
# View application logs
kamal app logs -f

# View specific service logs
kamal accessory logs postgres -f
kamal accessory logs redis -f

# Execute Shlink CLI commands
kamal app exec "bin/cli short-url:list"
kamal app exec "bin/cli api-key:generate"
kamal app exec "bin/cli visit:locate"

# SSH into the app container
kamal app exec -i bash

# Restart the application
kamal app restart

# View container status
kamal details

# Stop the application (keeps database and volumes)
kamal app stop

# Stop everything (including accessories)
kamal accessory stop --all
kamal app stop

# Remove everything (DESTRUCTIVE - deletes volumes)
kamal remove
```

### Database Management

```bash
# Run database migrations
kamal app exec "bin/cli db:migrate"

# Create database backup
kamal accessory exec postgres "pg_dump -U shlink shlink > /tmp/backup.sql"

# Access PostgreSQL directly
kamal accessory exec postgres -i "psql -U shlink -d shlink"
```

### API Key Management

Shlink requires API keys for authentication:

```bash
# Generate a new API key
kamal app exec "bin/cli api-key:generate"

# List all API keys
kamal app exec "bin/cli api-key:list"

# Disable an API key
kamal app exec "bin/cli api-key:disable <key>"
```

### Updating Environment Variables

1. Edit `config/deploy.yml` or `.env`
2. Push new environment:
   ```bash
   kamal env push
   ```
3. Restart the app:
   ```bash
   kamal app restart
   ```

## Accessing Your Shlink Instance

Once deployed, your Shlink instance will be available at:
- **Web API**: `https://YOUR_DOMAIN/rest/health` (health check)
- **API Documentation**: See [Shlink API Docs](https://shlink.io/documentation/api-docs)
- **Web Client**: Use [Shlink Web Client](https://app.shlink.io) with your domain and API key

### Testing the Deployment

```bash
# Check health endpoint
curl https://YOUR_DOMAIN/rest/health

# Generate a short URL (replace YOUR_API_KEY)
curl -X POST https://YOUR_DOMAIN/rest/v3/short-urls \
  -H "X-Api-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"longUrl": "https://example.com", "customSlug": "test"}'
```

## Monitoring and Maintenance

### View Logs

```bash
# Follow application logs
kamal app logs -f

# View last 100 lines
kamal app logs --lines 100

# View logs since specific time
kamal app logs --since 10m
```

### Performance Tuning

Adjust worker counts in `config/deploy.yml`:

```yaml
env:
  clear:
    WEB_WORKER_NUM: "4"    # HTTP workers (1-2 per CPU core)
    TASK_WORKER_NUM: "2"   # Background job workers
```

### Database Maintenance

```bash
# Check database size
kamal accessory exec postgres "psql -U shlink -d shlink -c 'SELECT pg_size_pretty(pg_database_size(current_database()));'"

# Vacuum database
kamal accessory exec postgres "psql -U shlink -d shlink -c 'VACUUM ANALYZE;'"
```

### SSL Certificate Renewal

Traefik automatically renews Let's Encrypt certificates. To check certificate status:

```bash
kamal traefik logs | grep -i certificate
```

## Rollback

If a deployment goes wrong:

```bash
# Rollback to previous version
kamal rollback [version]

# View available versions
kamal app version
```

## Backup and Recovery

### Backup

```bash
# Backup database
kamal accessory exec postgres "pg_dump -U shlink shlink" > shlink-backup-$(date +%Y%m%d).sql

# Backup persistent data volume
kamal app exec "tar czf - -C /etc/shlink/data ." > shlink-data-backup-$(date +%Y%m%d).tar.gz
```

### Restore

```bash
# Restore database
cat shlink-backup-20240101.sql | kamal accessory exec postgres -i "psql -U shlink -d shlink"

# Restore data directory (requires stopping the app first)
kamal app stop
kamal app exec "tar xzf - -C /etc/shlink/data" < shlink-data-backup-20240101.tar.gz
kamal app start
```

## Troubleshooting

### Check Service Status

```bash
# View all running containers
kamal details

# Check if services are healthy
kamal app details
kamal accessory details postgres
```

### Database Connection Issues

```bash
# Verify PostgreSQL is running
kamal accessory details postgres

# Test database connection from app container
kamal app exec "bin/cli db:migrate --dry-run"

# Check database logs
kamal accessory logs postgres
```

### SSL/Certificate Issues

```bash
# View Traefik logs
kamal traefik logs

# Restart Traefik
kamal traefik restart
```

### Container Won't Start

```bash
# View full logs
kamal app logs --lines 500

# Check server resources
kamal server exec "df -h && free -h"

# Manually inspect containers
kamal server exec "docker ps -a"
```

### Reset Everything (Nuclear Option)

```bash
# Remove all containers and volumes (DESTRUCTIVE!)
kamal remove
kamal accessory remove --all

# Redeploy from scratch
kamal deploy
```

## Production Best Practices

1. **Backups**: Set up automated database backups (daily recommended)
2. **Monitoring**: Integrate with monitoring tools (Datadog, New Relic, etc.)
3. **Secrets**: Use proper secret management, never commit `.env`
4. **Resources**: Monitor server resources and scale as needed
5. **Updates**: Regularly update Shlink, dependencies, and system packages
6. **Security**:
   - Use strong passwords for database and API keys
   - Keep server OS updated
   - Configure firewall rules (Kamal sets up basic rules)
   - Rotate API keys periodically

## Advanced Configuration

### Multiple Servers

Deploy to multiple servers for high availability:

```yaml
servers:
  web:
    hosts:
      - server1.example.com
      - server2.example.com
```

### Custom Database

Use external database instead of accessory:

```yaml
env:
  clear:
    DB_HOST: your-db-host.example.com
# Remove postgres accessory from config
```

### Using Different Runtime

Switch from RoadRunner to nginx+php-fpm:

```yaml
builder:
  args:
    SHLINK_RUNTIME: fpm

env:
  clear:
    SHLINK_RUNTIME: fpm
```

## Resources

- [Shlink Documentation](https://shlink.io/documentation/)
- [Kamal Documentation](https://kamal-deploy.org)
- [Shlink GitHub Repository](https://github.com/shlinkio/shlink)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)

## Getting Help

- [Shlink Community](https://github.com/shlinkio/shlink/discussions)
- [Kamal Discussion](https://github.com/basecamp/kamal/discussions)
- [Shlink Docker Image Docs](https://shlink.io/documentation/install-docker-image/)

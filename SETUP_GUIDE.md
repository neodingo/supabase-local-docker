# Supabase Local Docker Setup Guide

This guide will help you set up a local Supabase instance using Docker Compose.

## Prerequisites

Before you begin, make sure you have the following installed on your system:

- **Git**: [Download Git](https://git-scm.com/downloads)
- **Docker Desktop**:
  - [Windows](https://docs.docker.com/desktop/install/windows-install/)
  - [macOS](https://docs.docker.com/desktop/install/mac-install/)
  - [Linux](https://docs.docker.com/desktop/install/linux-install/)

## Quick Start

All necessary files have been set up in this repository. To start Supabase locally:

### 1. Pull Docker Images

```bash
docker compose pull
```

This will download all required Docker images for Supabase services.

### 2. Start Services

```bash
docker compose up -d
```

The `-d` flag runs the services in detached mode (background).

### 3. Verify Services

```bash
docker compose ps
```

Wait until all services show status as "running (healthy)". This may take a few minutes on first startup.

## Access Points

Once all services are running, you can access Supabase at:

- **Supabase Studio (Dashboard)**: http://localhost:8000
  - Username: `supabase`
  - Password: `this_password_is_insecure_and_should_be_updated`

- **REST API**: http://localhost:8000/rest/v1/
- **Auth API**: http://localhost:8000/auth/v1/
- **Storage API**: http://localhost:8000/storage/v1/
- **Realtime API**: http://localhost:8000/realtime/v1/

## Database Connection

Connect to PostgreSQL via the Supavisor connection pooler:

### Session-based connection (port 5432):
```bash
psql 'postgres://postgres.your-tenant-id:your-super-secret-and-long-postgres-password@localhost:5432/postgres'
```

### Transaction pooling (port 6543):
```bash
psql 'postgres://postgres.your-tenant-id:your-super-secret-and-long-postgres-password@localhost:6543/postgres'
```

**Default credentials:**
- Tenant ID: `your-tenant-id`
- Password: `your-super-secret-and-long-postgres-password`

## Configuration

The `.env` file contains all configuration settings. Key variables include:

### Security Settings (Required for Production)

**⚠️ IMPORTANT: Change these before going into production!**

- `POSTGRES_PASSWORD`: Database password
- `JWT_SECRET`: JWT authentication secret (minimum 32 characters)
- `ANON_KEY`: Anonymous user JWT key
- `SERVICE_ROLE_KEY`: Service role JWT key
- `DASHBOARD_USERNAME`: Studio dashboard username
- `DASHBOARD_PASSWORD`: Studio dashboard password
- `SECRET_KEY_BASE`: Realtime/Supavisor encryption key (minimum 64 characters)
- `VAULT_ENC_KEY`: Vault encryption key (minimum 32 characters)
- `PG_META_CRYPTO_KEY`: Connection string encryption key (minimum 32 characters)

### Application Settings

- `SITE_URL`: Your application's base URL (default: `http://localhost:3000`)
- `API_EXTERNAL_URL`: External API URL (default: `http://localhost:8000`)
- `SUPABASE_PUBLIC_URL`: External dashboard access URL (default: `http://localhost:8000`)

### Email Configuration

For production, configure SMTP settings:
- `SMTP_ADMIN_EMAIL`: Admin email address
- `SMTP_HOST`: SMTP server hostname
- `SMTP_PORT`: SMTP server port
- `SMTP_USER`: SMTP username
- `SMTP_PASS`: SMTP password
- `SMTP_SENDER_NAME`: Email sender name

**Note:** For local development, a test mail server is included (`supabase-mail`).

### Optional: OpenAI Integration

Add your OpenAI API key to enable AI-assisted SQL query writing:
```
OPENAI_API_KEY=your-openai-api-key
```

## Service Management

### Stop Services
```bash
docker compose stop
```

### Restart Services
```bash
docker compose down
docker compose up -d
```

### View Logs
```bash
# All services
docker compose logs

# Specific service
docker compose logs postgres

# Follow logs (real-time)
docker compose logs -f
```

### Complete Uninstall
```bash
# Stop and remove all containers and volumes
docker compose down -v

# Remove database data
rm -rf volumes/db/data/
```

## Advanced Configuration

### Using S3 for Storage

1. Edit `docker-compose.yml` and set:
   ```yaml
   STORAGE_BACKEND: s3
   GLOBAL_S3_BUCKET: your-bucket-name
   REGION: your-region
   ```

2. Configure AWS credentials in the environment.

### Direct PostgreSQL Access

To bypass Supavisor and connect directly to PostgreSQL:

1. Uncomment the PostgreSQL port mapping in `docker-compose.yml`:
   ```yaml
   ports:
     - "5432:5432"
   ```

2. Restart services: `docker compose down && docker compose up -d`

**⚠️ WARNING:** Exposing PostgreSQL directly requires proper firewall configuration!

### Multi-User Dashboard Access

To add multiple users to the dashboard:

1. Edit `./volumes/api/kong.yml`
2. Add credentials under `basicauth_credentials`:
   ```yaml
   basicauth_credentials:
     - consumer: DASHBOARD
       username: user_one
       password: password_one
     - consumer: DASHBOARD
       username: user_two
       password: password_two
   ```

3. Restart Kong: `docker compose restart kong`

### Rootless Docker Configuration

If using rootless Docker, edit `.env` and update:
```
DOCKER_SOCKET_LOCATION=/run/user/1000/docker.sock
```

## Updating Supabase

To update to the latest version:

1. Check for updates:
   - Review [CHANGELOG.md](./CHANGELOG.md) for breaking changes
   - Check [versions.md](./versions.md) for new image versions

2. Backup your database:
   ```bash
   docker compose exec postgres pg_dump -U postgres postgres > backup.sql
   ```

3. Update images:
   ```bash
   docker compose pull
   docker compose down
   docker compose up -d
   ```

## Troubleshooting

### Services not starting
- Check logs: `docker compose logs`
- Verify Docker is running: `docker ps`
- Ensure required ports are available (8000, 5432, 6543)

### Can't access Studio
- Verify Kong is running: `docker compose ps kong`
- Check firewall settings
- Try accessing: http://127.0.0.1:8000

### Database connection issues
- Verify PostgreSQL is healthy: `docker compose ps db`
- Check credentials in `.env` file
- Review logs: `docker compose logs db`

### Performance issues
- Increase Docker resource limits (CPU, Memory)
- Check `POOLER_DEFAULT_POOL_SIZE` and `POOLER_MAX_CLIENT_CONN` in `.env`

## Security Best Practices

For production deployments:

1. **Change all default passwords and secrets** in `.env`
2. **Generate new JWT keys** using a JWT generator tool
3. **Use a secrets management system** (Doppler, Infisical, AWS Secrets Manager, etc.)
4. **Set up SSL/TLS** using a reverse proxy (Nginx, Traefik, Caddy)
5. **Configure firewall rules** to restrict access
6. **Enable database backups** with a regular schedule
7. **Review CORS settings** in Kong configuration
8. **Monitor logs** for suspicious activity
9. **Keep services updated** regularly

## Support & Resources

- **Documentation**: https://supabase.com/docs/guides/self-hosting/docker
- **Discord**: https://discord.supabase.com
- **GitHub Discussions**: https://github.com/orgs/supabase/discussions
- **GitHub Issues**: https://github.com/supabase/supabase/issues

## What's Next?

Once your Supabase instance is running:

1. **Access the Studio** at http://localhost:8000
2. **Create your first table** using the Table Editor
3. **Set up authentication** for your application
4. **Configure storage buckets** for file uploads
5. **Test the APIs** using the API documentation in Studio

Enjoy your self-hosted Supabase instance!

# Supabase Local Docker - Quick Start

## TL;DR

```bash
# 1. Pull images
docker compose pull

# 2. Start services
docker compose up -d

# 3. Check status
docker compose ps

# 4. Access Studio
# Open http://localhost:8000 in your browser
# Login: supabase / this_password_is_insecure_and_should_be_updated
```

## Common Commands

### Starting & Stopping

```bash
# Start all services
docker compose up -d

# Stop all services
docker compose stop

# Restart all services
docker compose restart

# Stop and remove containers
docker compose down

# Stop and remove containers + volumes (DELETES DATA!)
docker compose down -v
```

### Monitoring

```bash
# View status of all services
docker compose ps

# View logs (all services)
docker compose logs

# View logs (specific service)
docker compose logs postgres
docker compose logs kong
docker compose logs auth

# Follow logs in real-time
docker compose logs -f

# View logs for last 100 lines
docker compose logs --tail=100
```

### Updating

```bash
# Pull latest images
docker compose pull

# Restart with new images
docker compose down && docker compose up -d
```

### Database Access

```bash
# Connect to PostgreSQL (session mode)
psql 'postgres://postgres.your-tenant-id:your-super-secret-and-long-postgres-password@localhost:5432/postgres'

# Connect to PostgreSQL (transaction pooling)
psql 'postgres://postgres.your-tenant-id:your-super-secret-and-long-postgres-password@localhost:6543/postgres'

# Backup database
docker compose exec postgres pg_dump -U postgres postgres > backup-$(date +%Y%m%d-%H%M%S).sql

# Restore database
docker compose exec -T postgres psql -U postgres postgres < backup.sql
```

### Service URLs

| Service | URL |
|---------|-----|
| Studio Dashboard | http://localhost:8000 |
| REST API | http://localhost:8000/rest/v1/ |
| Auth API | http://localhost:8000/auth/v1/ |
| Storage API | http://localhost:8000/storage/v1/ |
| Realtime API | http://localhost:8000/realtime/v1/ |

### Default Credentials

**Studio Dashboard:**
- Username: `supabase`
- Password: `this_password_is_insecure_and_should_be_updated`

**PostgreSQL:**
- User: `postgres.your-tenant-id`
- Password: `your-super-secret-and-long-postgres-password`

**⚠️ Change these before production use!**

## Troubleshooting

### Services won't start
```bash
# Check what's running
docker compose ps

# View error logs
docker compose logs

# Restart a specific service
docker compose restart kong
```

### Port conflicts
```bash
# Check what's using port 8000
lsof -i :8000  # macOS/Linux
netstat -ano | findstr :8000  # Windows

# Edit .env to use different ports
KONG_HTTP_PORT=8001
```

### Reset everything
```bash
# Nuclear option - removes everything
docker compose down -v
rm -rf volumes/db/data/
docker compose up -d
```

### Can't access Studio
1. Check Kong is running: `docker compose ps kong`
2. Try http://127.0.0.1:8000 instead of localhost
3. Check firewall settings
4. View Kong logs: `docker compose logs kong`

## Next Steps

1. Read [SETUP_GUIDE.md](./SETUP_GUIDE.md) for detailed configuration
2. Access Studio at http://localhost:8000
3. Create your first database table
4. Set up authentication in your app
5. Configure storage buckets

## Support

- Documentation: https://supabase.com/docs/guides/self-hosting/docker
- Discord: https://discord.supabase.com
- GitHub: https://github.com/supabase/supabase

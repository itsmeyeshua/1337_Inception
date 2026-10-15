# Inception

A complete web infrastructure built with Docker Compose, featuring NGINX, WordPress + PHP-FPM, MariaDB, and bonus services (Redis cache, static site, Adminer). All containers are built from scratch using Debian Bullseye, with persistent storage via named volumes.

---

![Inception Demo](inception_demo.gif)



## Stack Overview

| Service | Purpose | Port (internal) | Host port |
|---|---|---|---|
| NGINX | HTTPS reverse proxy | 443 | 443 |
| WordPress + PHP-FPM | Blog platform | 9000 | – |
| MariaDB | Database | 3306 | – |
| Redis (bonus) | Object cache | 6379 | – |
| Static site (bonus) | Pure HTML/CSS page | 3030 | – |
| Adminer (bonus) | Database management UI | 8080 | – |

Only NGINX is exposed to the host (port 443). All internal communication happens over the `inception_network` bridge network.

---

## Features

### Mandatory

- NGINX with TLSv1.2 only (self-signed certificate)
- WordPress installed and configured via WP-CLI
- MariaDB with a dedicated database user (`wpuser`)
- Two persistent named volumes (`db_data`, `wp_files`) stored in `/home/zguellou/data/`
- Healthchecks for MariaDB and WordPress
- Automatic container restart on crash
- No `latest` tags, no infinite loops, no background daemons

### Bonus

- Redis cache - WordPress object cache plugin activated, drop-in installed
- Static website - standalone HTML/CSS page served independently
- Adminer - lightweight database web interface

---

## Project Structure

```
inception/
├── Makefile
├── README.md
├── srcs/
│   ├── .env                  # environment variables (not committed)
│   ├── docker-compose.yml
│   └── requirements/
│       ├── mariadb/
│       │   ├── Dockerfile
│       │   └── tools/mariadb_init.sh
│       ├── nginx/
│       │   ├── Dockerfile
│       │   └── conf/nginx.conf
│       ├── wordpress/
│       │   ├── Dockerfile
│       │   ├── conf/www.conf
│       │   └── tools/wordpress_init.sh
│       └── bonus/
│           ├── redis/
│           ├── static/
│           │   ├── Dockerfile
│           │   ├── conf/nginx.conf
│           │   └── site/index.html
│           └── adminer/
│               └── Dockerfile
```

---

## Usage

### Prerequisites

- Linux (Debian/Ubuntu recommended)
- Docker Engine + Docker Compose
- Git
- `sudo` access

### Quick Start

```bash
git clone [https://github.com/itsmeyeshua/1337_Inception.git]
cd 1337_Inception
echo "127.0.0.1 zguellou.42.fr" | sudo tee -a /etc/hosts
mkdir -p /home/zguellou/data/{mariadb,wordpress}
make up
```

Open your browser at `https://zguellou.42.fr` and accept the self-signed certificate warning.

### Makefile Commands

| Command | Action |
|---|---|
| `make up` | Start all containers (foreground) |
| `make down` | Stop all containers, keep volumes |
| `make rebuild` | Rebuild images and start |
| `make clean` | Stop containers and remove images |
| `make re` | `down` + `up` |

### Access Points

| Service | URL |
|---|---|
| WordPress | https://zguellou.42.fr |
| WP Admin | https://zguellou.42.fr/wp-admin |
| Static site | https://zguellou.42.fr/static |
| Adminer | https://zguellou.42.fr/adminer |

### Default Credentials

| Role | Username | Password |
|---|---|---|
| WordPress admin | `zguellou_adm` | `wpadminpassword` |
| WordPress author | `zguellou_author` | `wpuserpassword` |
| MariaDB (`wpuser`) | `wpuser` | `mariadbpassword` |
| MariaDB (root) | `root` | `rootmariadbpassword` |

To change credentials, edit `srcs/.env` and run `make re`.

---

## Configuration Details

### Environment Variables (`.env`)

```bash
DOMAIN_NAME=zguellou.42.fr

MARIADB_HOST=mariadb
MARIADB_DATABASE=wordpress
MARIADB_USER=wpuser
MARIADB_PASSWORD=mariadbpassword
MARIADB_ROOT_PASSWORD=rootmariadbpassword

WP_TITLE="Inception Blog"
WP_ADMIN_USER=zguellou_adm
WP_ADMIN_PASSWORD=wpadminpassword
WP_ADMIN_EMAIL=admin@mail.com
WP_USER=zguellou_author
WP_USER_EMAIL=author@mail.com
WP_USER_PASSWORD=wpuserpassword
```

### Persistent Storage

Data is kept in named volumes bound to host directories:

| Volume | Host path |
|---|---|
| `db_data` | `/home/zguellou/data/mariadb` |
| `wp_files` | `/home/zguellou/data/wordpress` |

After `make clean`, these directories remain untouched - data persists across container removals.

---

## Technical Notes

### Containers vs Virtual Machines

Containers share the host kernel via Linux namespaces and cgroups - they start in seconds and use minimal RAM. Virtual machines emulate hardware with a full guest OS, which offers stronger isolation at the cost of speed and resource usage. This project uses containers for efficiency and portability.

### Secrets vs Environment Variables

Environment variables (`.env`) are straightforward but not secure - they are visible in `docker inspect` output and logs. Docker secrets (Swarm mode) mount sensitive values as temporary in-memory files. Secrets are not used here for simplicity, but are recommended for any production deployment.

### Docker Network vs Host Network

`network_mode: host` is explicitly forbidden by the project requirements, as it eliminates container isolation. This project uses a user-defined bridge network (`inception_network`), which provides automatic DNS resolution between containers - for example, `wordpress` can reach `mariadb` by name.

### Named Volumes vs Bind Mounts

Direct bind mounts (`-v /host:/container`) are forbidden for persistent data in this project. Named volumes are Docker-managed and used here with `driver_opts` to bind them to `/home/zguellou/data/`, satisfying both the "named volumes" and "data stored in /home/login/data/" requirements.

### Entrypoint Scripts

Each service's init script ends with `exec`, which replaces the shell process with the main service process (e.g., `mysqld`, `php-fpm`). This ensures the process runs as PID 1 and stays in the foreground - without it, the container would exit immediately.

### Healthchecks

- **MariaDB:** `mariadb-admin ping -h localhost -p${MARIADB_ROOT_PASSWORD}` - confirms the server is ready before WordPress attempts to connect.
- **WordPress:** `php-fpm7.4 -t` - validates the PHP-FPM configuration.

---

## Docker Infrastructure - How It Works

1. **Build** - `docker build` reads each Dockerfile, executes instructions in temporary containers, and commits read-only layers. The final image is a stack of those layers.
2. **Run** - The Docker daemon (`dockerd`) delegates to `containerd`, which creates a `containerd-shim` process. The shim sets up Linux namespaces (PID, mount, network, UTS, IPC) and cgroups, then starts the entrypoint.
3. **Inside the container** - The main process sees itself as PID 1, has its own filesystem, its own IP address on the bridge network, and defined resource limits.
4. **Stop** - `docker stop` sends `SIGTERM` to PID 1. The container exits cleanly; volumes persist.

---

## Bonus Details

### Redis Cache

The WordPress Redis Object Cache plugin is installed and activated via WP-CLI. The constants `WP_REDIS_HOST` and `WP_REDIS_PORT` are injected into `wp-config.php`, and the `object-cache.php` drop-in is enabled with `wp redis enable`. If that command is unavailable, the script falls back to copying the file manually.

### Static Site

A standalone HTML/CSS page with no PHP or JavaScript frameworks. It is served by a dedicated NGINX container listening on port 3030. The main NGINX proxy forwards `/static/` requests to that container.

### Adminer

A lightweight PHP database administration tool downloaded directly from the official source. It runs via PHP's built-in web server (`php -S 0.0.0.0:8080`). NGINX proxies `/adminer/` to `adminer:8080/`. Connections use `wpuser` credentials - root login from remote is disabled.

---

## Testing

```bash
# Check all containers are healthy
docker ps

# Inspect MariaDB tables
docker exec -it mariadb mysql -u wpuser -p -e "SHOW TABLES;" wordpress

# Verify Redis cache status
docker exec wordpress wp redis status --allow-root

# Test static page
curl -k https://zguellou.42.fr/static

# Open Adminer
open https://zguellou.42.fr/adminer
```

### Persistence Test

1. Add a comment or edit a page in WordPress.
2. Reboot the VM.
3. Run `make up` again - all data and changes should still be present.

---

## Makefile Reference

```makefile
COMPOSE = docker compose -f srcs/docker-compose.yml

up:       $(COMPOSE) up
down:     $(COMPOSE) down
rebuild:  $(COMPOSE) up --build
clean:    $(COMPOSE) down --rmi all
re:       down up
```

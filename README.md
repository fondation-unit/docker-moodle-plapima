# Docker Moodle

A Docker Compose stack for deploying Moodle with a Traefik proxy.

## Docker Compose breakdown

### Stacks:

- `moodle` - The Moodle PHP-FPM application container
- `moodle-web` - Nginx container exposing Moodle to Traefik
- `db` - MariaDB container for Moodle's database
- `redis` - Redis container for caching and session storage
- `traefik` - Traefik reverse proxy handling routing and HTTPS

### Volumes:

| Volume        | Purpose                                                                                                          |
| ------------- | ---------------------------------------------------------------------------------------------------------------- |
| `moodle_src`  | The Moodle application source code. Mounted inside the Moodle container at `/var/www/html`.                      |
| `moodle_data` | The moodledata (cache, sessions, files, uploaded content). Mounted at `/var/moodledata` in the Moodle container. |
| `db_data`     | The MariaDB database persistence.                                                                                |
| `redis_data`  | Redis data persistence (if configured) for caching and session storage.                                          |

### Moodle sources:

Download and place the Moodle source files in the [moodle/src](moodle/src) folder.

You should have a structure like: `moodle/src/[ Moodle sources files]`.

## Installation

1. Copy the sample file [.env-sample](.env-sample) as `.env` and fill in the missing information.

2. Create the network:

```bash
sudo docker network create web
sudo docker network create backend
sudo docker network create socket
```

3. Prepare the Docker stack:

- Edit your `.env` file
- Configure the `traefik/acme.json` file with the right permissions:

```bash
sudo chmod 600 traefik/acme.json
sudo chown $USER:$USER traefik/acme.json
```

- Download and prepare Moodle sources:

```bash
sudo rm moodle/src/.keep
sudo git clone -b MOODLE_405_STABLE https://github.com/moodle/moodle.git moodle/src
```

4. Build the stack:

```bash
sudo docker compose build
```

5. Launch the app:

```bash
sudo docker compose up -d
```

6. Copy and activate the systemd service:

```bash
cp infra/systemd/docker-moodle.service /etc/systemd/system
sudo systemctl daemon-reload
sudo systemctl enable docker-moodle.service
sudo systemctl start docker-moodle.service
```

## Traefik

Uncomment the following lines in `docker-compose.yml` to let Traefik display debug logs:

```bash
- "--log.level=DEBUG"
- "--accesslog=true"
- "--accesslog.format=json"
```

## Database

Log into the MariaDB container:

```bash
sudo docker compose exec db mariadb -u moodle -p moodle
```

## Stats

Real time stats:

```bash
sudo docker stats
```

Observe dockerd processes:

```bash
ps aux | grep dockerd | grep -v grep
```

Memory use by dockerd daemon:

```bash
ps aux | grep dockerd | awk '{print $4, $11}' | sort -nr
ps aux --sort=-%mem | head -20
```

App & Traefik logs:

```bash
sudo docker compose logs -f moodle
sudo docker logs traefik
```

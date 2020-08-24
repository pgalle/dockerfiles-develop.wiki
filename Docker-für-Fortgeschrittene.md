# Docker für Fortgeschrittene und docker-compose

Mehrere Container und/oder komplexere Setups sollten mit einem Orchestrator verwalten werden. Für die lokale Entwicklung oder single Host Setups ist docker-compose ideal und wird häufig eingesetzt.

In Kombination mit Docker Swarm kann es auch für Multi Host Setups eingesetzt werden, hier ist aber Kubernetes/Helm verbreiteter.

## Installation

- https://docs.docker.com/compose/install/
- oder aus [dockerfiles-develop](https://github.com/mcnilz/dockerfiles-develop) `./bin/docker-compose` ausführen.

## Beispiel docker-compose.yml

aus

```bash
docker run --detach --volume "demo-mysql-data:/var/lib/mysql" \
    --name demo-mysql mysql:8.0 \
    --publish "127.0.0.1:13306:3306" \
    mysqld --default-authentication-plugin=mysql_native_password
```

wird

```yaml
# docker-compose.yml

version: "2.4"

services:
  mysql:
    image: mysql:8.0
    volumes:
      - mysql-data:/var/lib/mysql
    command:
      - "mysqld"
      - "--default-authentication-plugin=mysql_native_password"
    environment:
      - "MYSQL_ROOT_PASSWORD=root"
    ports:
      - "127.0.0.1:3306:3306"

volumes:
  mysql-data:
    name: demo-mysql
```

```bash
docker-compose up -d
```

## Die wichtigsten Kommandos

|                            |                                                  |
| -------------------------- | ------------------------------------------------ |
| `docker-compose up -d`     | alle Services (Stack) als Daemon starten         |
| `docker-compose ps`        | Status aller Services                            |
| `docker-compose start ...` | Container starten                                |
| `docker-compose stop ...`  | Container stoppen                                |
| `docker-compose rm ...`    | Container entfernen                              |
| `docker-compose down`      | Stack stoppen und entfernen                      |
| `docker-compose run ...`   | einzelnen Service ausführen                      |
| `docker-compose exec ...`  | einen Prozess innerhalb eines Services ausführen<br />z.B.  `docker-compose exec mysql bash -l`

## docker run und docker-compose Entsprechungen

| docker run             | docker-compose           |                                       |
| ---------------------- | ------------------------ | ------------------------------------- |
| `--name`               | `services:`              | Container bekommen Namen der Services |
| `--volume`             | `volumes:`               |
| `--publish`            | `ports:`                 |
| `--environment`        | `environment:`           |
| `IMAGE`                | `image:`                 |
| `[COMMAND] [ARG...]`   | `command:`               |
| `--network`            | `networks:`              |
| `--restart`            | `restart:`               |
| `--label`              | `labels:`                |

## Mehrere Services

```yaml
version: "2.4"

services:
  mysql:
    image: mysql:8.0
    volumes:
      - ./mysql-data:/var/lib/mysql
    command:
      - "mysqld"
      - "--default-authentication-plugin=mysql_native_password"
    environment:
      - "MYSQL_ROOT_PASSWORD=root"
      - "MYSQL_USER=wordpress"
      - "MYSQL_PASSWORD=wordpress"
      - "MYSQL_DATABASE=wordpress"
    ports:
      - "127.0.0.1:3406:3306"

  wordpress:
    image: wordpress
    volumes:
      - "./html:/var/www/html"
    environment:
      - "WORDPRESS_DB_HOST=mysql"
      - "WORDPRESS_DB_USER=wordpress"
      - "WORDPRESS_DB_PASSWORD=wordpress"
      - "WORDPRESS_DB_NAME=wordpress"
    ports:
      - "127.0.0.1:18080:80"
```

- MySQL Service
  - data volume jetzt mit relativem Path
  - leere default DB und user über Umgebungsvariablen
- Wordpress Service:
  - offizielles Image von [hub.docker.com](https://hub.docker.com/_/wordpress)
  - Datenbank Einstellungen über Umgebungsvariablen
  - Volume mit Webroot

## Container nicht als root laufen lassen

- Schon beim Build des Images festlegen
  ```Dockerfile
  USER 1000:1000
  ``
- Beim Start mit `docker run`
  ```bash
  docker run --user 1000:1000 ...
  ```
- docker-compose.yml
  ```yaml
  user: "1000:1000"
  ```

Man kann auch den Namen des Users angeben, dann muss der User aber schon im Image unter `/etc/passwd` existieren.

### Container mit gleichem User wie lokal laufen lassen (Linux)

```bash
docker run --user $(id -u):$(id -g) \
  --volume /etc/passwd:/etc/passwd:ro \
  --volume /etc/group:/etc/group:ro \
  --volume "$HOME:$HOME" -w "$(pwd)" --rm -ti debian bash -l
```

```yaml
# docker-compose.yml
    volumes:
      - /etc/passwd:/etc/passwd:ro
      - /etc/group:/etc/group:ro
    user: "1000:1000"
```

## `.env` file

Mit `.env` Dateien können variable Stellen in der `docker-compose.yml` konfigurierbar gemacht werden:

```yaml
version: "2.4"

services:
  mysql:
    image: ${MYSQL_IMAGE:-mysql:8.0}
    volumes:
      - ./mysql-data:/var/lib/mysql
    command:
      - "mysqld"
      - "--default-authentication-plugin=mysql_native_password"
    environment:
      - "MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD:?Bitte MYSQL_ROOT_PASSWORD setzen}"
      - "MYSQL_USER=${MYSQL_USER:-wordpress}"
      - "MYSQL_PASSWORD=${MYSQL_PASSWORD:?Bitte MYSQL_PASSWORD setzen}"
      - "MYSQL_DATABASE=${MYSQL_DATABASE:-wordpress}"
    ports:
      - "127.0.0.1:3406:3306"

  wordpress:
    image: wordpress
    volumes:
      - "./html:/var/www/html"
      - /etc/passwd:/etc/passwd:ro
      - /etc/group:/etc/group:ro
    environment:
      - "WORDPRESS_DB_HOST=mysql"
      - "WORDPRESS_DB_USER=${MYSQL_USER:-wordpress}"
      - "WORDPRESS_DB_PASSWORD=${MYSQL_PASSWORD:?Bitte MYSQL_PASSWORD setzen}"
      - "WORDPRESS_DB_NAME=${MYSQL_DATABASE:-wordpress}"
    ports:
      - "127.0.0.1:18080:80"
    user: "${USER_UID:?Bitte echo USER_UID=$(id -u) >> .env ausführen}:${USER_GID:?Bitte echo USER_GID=$(id -g) >> .env ausführen}"
    sysctls:
    - net.ipv4.ip_unprivileged_port_start=0
```

```
# .env
MYSQL_ROOT_PASSWORD=root
MYSQL_PASSWORD=wordpress
USER_UID=1000
USER_GID=1000
```

### [Substitutionsregeln](https://docs.docker.com/compose/compose-file/#variable-substitution)

- `${VARIABLE:-default}` default, wenn nicht gesetzt oder leer
- `${VARIABLE-default}` default, wenn nicht gesetzt
- `${VARIABLE:?err}` Fehler, wenn nicht gesetzt oder leer
- `${VARIABLE?err}` Fehler, wenn nicht gesetzt

## [Netzwerke](https://docs.docker.com/compose/networking/)

```bash
docker network list
```

```bash
docker-compose down
```

```yaml
# docker-compose.mysql.yml
version: "2.4"

services:
  mysql:
    image: ${MYSQL_IMAGE:-mysql:8.0}
    volumes:
      - ./mysql-data:/var/lib/mysql
    command:
      - "mysqld"
      - "--default-authentication-plugin=mysql_native_password"
    environment:
      - "MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD:?Bitte MYSQL_ROOT_PASSWORD setzen}"
      - "MYSQL_USER=${MYSQL_USER:-wordpress}"
      - "MYSQL_PASSWORD=${MYSQL_PASSWORD:?Bitte MYSQL_PASSWORD setzen}"
      - "MYSQL_DATABASE=${MYSQL_DATABASE:-wordpress}"
    ports:
      - "127.0.0.1:3406:3306"
```

```bash
docker-compose -f docker-compose.mysql.yml -p mysql up -d
```

```yaml
# docker-compose.yml
version: "2.4"

networks:
  mysql:
    external:
      name: mysql_default

services:
  wordpress:
    image: wordpress
    networks:
      - mysql
      - default
    volumes:
      - "./html:/var/www/html"
      - /etc/passwd:/etc/passwd:ro
      - /etc/group:/etc/group:ro
    environment:
      - "WORDPRESS_DB_HOST=mysql"
      - "WORDPRESS_DB_USER=${MYSQL_USER:-wordpress}"
      - "WORDPRESS_DB_PASSWORD=${MYSQL_PASSWORD:?Bitte MYSQL_PASSWORD setzen}"
      - "WORDPRESS_DB_NAME=${MYSQL_DATABASE:-wordpress}"
    ports:
      - "127.0.0.1:18080:80"
    user: "${USER_UID:?Bitte echo USER_UID=$(id -u) >> .env ausführen}:${USER_GID:?Bitte echo USER_GID=$(id -g) >> .env ausführen}"
    sysctls:
      - net.ipv4.ip_unprivileged_port_start=0
```

## "webvariants" dev stack

- https://hub.docker.com/r/webvariants/php

  Universelles Basis Image für PHP. Muss mit Umgebungsvariablen konfiguriert werden.

  ```yml
  version: "2.4"

  networks:
    mysql:
      external:
        name: mysql_default

  services:
    wordpress:
      image: webvariants/php:7.3
      networks:
        - mysql
        - default
      volumes:
        - "./html:/app"
        - /etc/passwd:/etc/passwd:ro
        - /etc/group:/etc/group:ro
      environment:
        - "PHP_IMAGE_VERSION=2"
      ports:
        - "127.0.0.1:18080:80"
      user: "${USER_UID:?Bitte echo USER_UID=$(id -u) >> .env ausführen}:${USER_GID:?Bitte echo USER_GID=$(id -g) >> .env ausführen}"
      sysctls:
      - net.ipv4.ip_unprivileged_port_start=0
  ```

- https://github.com/pgalle/dockerfiles-develop

  vollständiger Basis Stack mit

  - mysql 5.7 und 8.0
  - nginx load balancer (automatische Konfiguration)
  - maildev
  - phpmyadmin
  - portainer
  - xhgui
  - mkcert%  

Verwendung des Basis Stack bspw. mit folgender `docker-compose.yml`

``` yaml
version: "3"

networks:
  proxy:
    external:
      name: ${PROXY_NETWORK:-proxy}
services:
  bookstack:
    image: linuxserver/bookstack
    environment:
      - PUID=1000
      - PGID=1000
      - DB_HOST=bookstack_db
      - DB_USER=bookstack
      - DB_PASS=root
      - DB_DATABASE=bookstackapp
    volumes:
      - ./data:/config   
    networks:
      - ${PROXY_NETWORK:-proxy}
      - default
    labels:
      - traefik.port=80
      - >-
        traefik.frontend.rule=Host:
        ${HOST:-bookstack.local},
      - traefik.frontend.passHostHeader=true
      - traefik.docker.network=${PROXY_NETWORK:-proxy}
    ports:
      - 6875:80
    restart: unless-stopped
    depends_on:
      - bookstack_db

  bookstack_db:
    image: linuxserver/mariadb
    environment:
      - PUID=1000
      - PGID=1000
      - MYSQL_ROOT_PASSWORD=root
      - TZ=Europe/London
      - MYSQL_DATABASE=bookstackapp
      - MYSQL_USER=bookstack
      - MYSQL_PASSWORD=root
    volumes:
      - ./data:/config
    restart: unless-stopped
```

Vor dem Starten sollte unter `/etc/hosts` noch

```
127.0.0.1    boockstack.local
```

eingetragen werden. Anschließend sind (optionale SSL Zertifikatserzeugung) folgende Befehle auszuführen:

```
path/to/dockerfiles-develop/dev/host_certs
path/to/dockerfiles-develop/dev/nginx-reload-conf
```
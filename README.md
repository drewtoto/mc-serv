A (quick and dirty) collection of Minecraft personal server configurations.

### Purpose

The purpose of this Minecraft server was to enable multiple people (me and my 
kids) to join a private world using a collection of mixed devices running on our
home network.  There are various tips and tricks to get this running, and recent
changes brought on by 1.26.70 were enough to finally start documenting the
setup.

## Applications, services, and hardware

| Name | Purpose | Notes | Link |
|--- |--- |---- |--- |
| PaperMC | The minecraft server | I wanted a Java server | https://papermc.io/ |
| GeyserMC | Console (bedrock) clients to join Java servers | My use case is Nintendo Switch | https://geysermc.org/ |
| Floodgate | Console (bedrock) accounts can be used with Java servers | Again Nintendo Switch | https://geysermc.org/wiki/floodgate/ |
| BedrockConnect | Allow consoles to use _any_ server | Nintendo Switch is very restrictive! | https://github.com/Pugmatt/BedrockConnect |
| BCMain friend | To share the BedrockConnect server join option | Seriously, Nintendo Switch is over the top! | https://github.com/Pugmatt/BedrockConnect#add-friend-method |
| nginx | Reverse proxy for HTTPS | 1.26.70 requires HTTPS signaling for consoles | https://nginx.org/ |
| duckdns.org | Free DDNS host for TLS certificate | I'm a new user, but great experience so far! | https://duckdns.org |
| Let's Encrypt / Certbot | Obtaining a free TLS certificate | Long time user, they are the best! | https://letsencrypt.org / https://certbot.eff.org |
| Nintendo Switch | Platform for kids | I'm an original NES user! | https://www.nintendo.com/us/gaming-systems/switch/ |
| Raspberry Pi | Run the entire Minecraft server | Raspberry Pi 5 Model B (8GB) w/ 250GB NVMe | https://www.raspberrypi.com/ |
| Docker | Run most (all?) services in containers | Containers make things easy! | https://docker.com |
| ASUS Router | Forward ports 80 and 19135 to 192.168.1.100 (nginx) | Port 80 for certs, port 19135 for HTTPS signaling | |

## Configuration

### PaperMC

All connections will go through nginx on 25565.

**`server.properties`**
```env
# nginx forwards port 25565 here
server-port=25566
```

### GeyserMC

- The signaling server will listen on 19136 (tcp).  
- Minecraft data port is 19134 (udp).  
- The server (raspi) is 192.168.1.100.

**`config.yml`**
```yaml
bedrock:
  address: 0.0.0.0
  port: 19136
  webrtc-port: 19134
  transport: nethernet
  mode: builtin
  advertise-addresses:
  - 192.168.1.100
  stun-discovery: false
java:
  auth-type: floodgate
```

### Floodgate

No changes here.

### BedrockConnect

This will run in a Docker container.

- Custom servers stored in srv.json.
- Set BedrockConnect webrtc port to the Geyser port (19136).
- Set the server configuration port to the nginx TLS port (19135).
- Script to build a local image.
- A `Dockerfile` for the Docker image build.

**`bc-start.sh`**
```bash
#!/usr/bin/env bash

docker stop bc-mc && docker rm bc-mc

docker run \
  -d \
  --name bc-mc \
  --restart always \
  -p 19132:19132/udp \
  -p 19132:19132/tcp \
  -v /home/user_change_me/apps/bc/srv.json:/brc/custom_servers.json \
  -e BC_WEBRTC_PORT=19136 \
  -e BC_DEBUG=true \
  rpi-mc/bedrock-connect
```

**`bc-build.sh`**
```bash
#!/usr/bin/env bash

cur_dir=$(pwd)

cd /home/user_change_me/apps/bc && \
  docker build -t rpi-mc/bedrock-connect . && \
  cd ${cur_dir}
```

**`Dockerfile`**
```
FROM eclipse-temurin:21-jre-alpine
RUN mkdir /brc
ADD https://github.com/Pugmatt/BedrockConnect/releases/latest/download/BedrockConnect-1.0-SNAPSHOT.jar /brc
WORKDIR /brc
EXPOSE 19132/udp
CMD ["java", "-Xms512M", "-Xmx512M", "-jar", "BedrockConnect-1.0-SNAPSHOT.jar","nodb=true", "custom_servers=/brc/custom_servers.json"]
```

**`srv.json`**
```json
[
  {
    "name": "A Mineraft Server",
    "iconUrl": "https://i.imgur.com/3BmFZRE.png",
    "address": "192.168.1.100",
    "port": 19135
  }
]
```

### nginx

nginx will also run as a Docker container.

- Uses minecraft_change_me.duckdns.org.  Create your own free DDNS subdomain.
- Port 19135 is where the public HTTPS SSL/TLS signaling server listens.
  - Let's Encrypt certificates secure this.
  - Configured as reverse proxy to forward data to Geyser on 19136.   
- The `stream` block forwards Java clients (25565) data to Paper
  at 25566.

**`nginx.conf`**
```conf
worker_processes auto;

events {
    worker_connections 1024;
}

http {
    # Acme challenge
    server {
        listen 80;
        server_name minecraft_change_me.duckdns.org;

        location /.well-known/acme-challenge/ {
            root /var/www/certbot;
        }

        location / {
            return 404;
        }
    }

    # Geyser NetherNet HTTPS signaling
    server {
        listen 19135 ssl;
        server_name minecraft_change_me.duckdns.org;

        ssl_certificate
            /etc/nginx/certs/fullchain.pem;

        ssl_certificate_key
            /etc/nginx/certs/privkey.pem;

        ssl_protocols TLSv1.2 TLSv1.3;

        location / {
            proxy_pass http://127.0.0.1:19136;

            proxy_http_version 1.1;

            proxy_set_header Host $host;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}

stream {

    # Java Minecraft - Paper
    server {
        listen 25565;

        proxy_pass 127.0.0.1:25566;

        proxy_connect_timeout 5s;
        proxy_timeout 1h;
    }

}
```

**`run.sh`**
```bash
#!/usr/bin/env bash

set -Eeuo pipefail

CONTAINER_NAME="minecraft-nginx"
IMAGE="nginx:stable-alpine"
CONFIG_DIR="/home/user_change_me/apps/nginx"
CONFIG_FILE="${CONFIG_DIR}/nginx.conf"

# Verify Docker is available
if ! command -v docker >/dev/null 2>&1; then
    echo "ERROR: Docker is not installed."
    exit 1
fi

if ! docker info >/dev/null 2>&1; then
    echo "ERROR: Cannot communicate with Docker."
    exit 1
fi

# Verify configuration exists
if [[ ! -f "$CONFIG_FILE" ]]; then
    echo "ERROR: Missing configuration: $CONFIG_FILE"
    exit 1
fi

echo "Pulling NGINX image..."
docker pull "$IMAGE"

echo "Validating NGINX configuration..."

docker run --rm \
    --network host \
    --mount "type=bind,src=${CONFIG_FILE},dst=/etc/nginx/nginx.conf,readonly" \
    --mount "type=bind,src=/home/user_change_me/apps/nginx/acme,dst=/var/www/certbot,readonly" \
    --mount "type=bind,src=/home/user_change_me/apps/nginx/certs,dst=/etc/nginx/certs,readonly" \
    "$IMAGE" nginx -t

echo "Removing existing container if present..."

if docker container inspect "$CONTAINER_NAME" >/dev/null 2>&1; then
    docker rm -f "$CONTAINER_NAME"
fi

echo "Starting NGINX..."

docker run -d \
    --name "$CONTAINER_NAME" \
    --network host \
    --restart unless-stopped \
    --mount "type=bind,src=${CONFIG_FILE},dst=/etc/nginx/nginx.conf,readonly" \
    --mount "type=bind,src=/home/user_change_me/apps/nginx/acme,dst=/var/www/certbot,readonly" \
    --mount "type=bind,src=/home/user_change_me/apps/nginx/certs,dst=/etc/nginx/certs,readonly" \
    "$IMAGE"

echo
echo "NGINX started successfully."
echo
docker ps --filter "name=${CONTAINER_NAME}"
```

nginx files:

```bash
/home/user_change_me/apps/nginx/
├── acme/
├── certs/
│   ├── fullchain.pem
│   ├── privkey.pem
├── run.sh
└── nginx.conf
```

### Certbot

EFF certbot to automatically fetch Let's Encrypt certificates.
- Requires either access to (DNS-01) DNS TXT entry or (HTTP-01) HTTP token file
  to complete the authentication.
- This guide uses nginx port 80 for HTTP-01 challenge.

Script to initially obtain TLS certificates.

**`run.sh`**
```bash
#!/usr/bin/env bash

set -Eeuo pipefail

sudo docker run --rm -it \
  -v /etc/letsencrypt:/etc/letsencrypt \
  -v /var/lib/letsencrypt:/var/lib/letsencrypt \
  -v /home/user_change_me/apps/nginx/acme:/var/www/certbot \
  certbot/certbot certonly \
  -v \
  --webroot \
  -w /var/www/certbot \
  -d minecraft_change_me.duckdns.org \
  --email username_change_me@gmail.com \
  --agree-tos \
  --no-eff-email
```

Script to renew TLS certificates.

**`renew.sh`**
```bash
#!/usr/bin/env bash

set -Eeuo pipefail

docker run --rm \
    -v /etc/letsencrypt:/etc/letsencrypt \
    -v /var/lib/letsencrypt:/var/lib/letsencrypt \
    -v /home/user_change_me/apps/nginx/acme:/var/www/certbot \
    certbot/certbot renew --quiet

sudo install -m 644 \
  /etc/letsencrypt/live/minecraft_change_me.duckdns.org/fullchain.pem \
  /home/user_change_me/apps/nginx/certs/fullchain.pem

sudo install -m 600 \
  /etc/letsencrypt/live/minecraft_change_me.duckdns.org/privkey.pem \
  /home/user_change_me/apps/nginx/certs/privkey.pem

# Reload NGINX to use the renewed certificate
docker exec minecraft-nginx nginx -s reload
```

User `root` crontab.

**`sudo crontab -e`**
```crontab
17 3 * * * /home/user_change_me/apps/certbot/renew.sh
```

xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

A collection of Minecraft personal server configurations.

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

## Configuration

### PaperMC

### GeyserMC

### Floodgate

### BedrockConnect

### nginx

### Certbot


# Guide:

**Requirements:**
* A VPS with shell/SSH access
* An active account at NordVPN (https://nordvpn.com/)
* A domain or subdmomain name pointing to your server IP address
* **Docker** + **docker-compose** installed
  - example guide: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04


To do the following you need to SSH into your server



***

Create a directory to store the project:

```bash
mkdir ~/rapidbay
```

Open the directory:

```bash
cd ~/rapidbay
```

Create a file called _**Caddyfile**_ with the following contents(replace yourdomain.com with your domain/subdomain):
```
yourdomain.com {
   proxy / nordvpn:5000 {
     transparent
   }
}
jackett.yourdomain.com {
   proxy / jackett:9117 {
     transparent
   }
}
```

Create a file called _**docker-compose.yml**_ with the following content:
```yml
version: "3"

services:

  nordvpn:
    cap_add:
    - NET_ADMIN
    devices:
      - /dev/net/tun
    environment:
      - USER=<YOUR NORDVPN USERNAME/EMAIL>
      - PASS=<YOUR NORDVPN PASSSORD>
      - COUNTRY=<YOUR DESIRED COUNTRY e.g. Netherlands>
    image: "azinchen/nordvpn"

  jackett:
    image: linuxserver/jackett
    volumes:
      - ./.jackett:/config

  rapidbay:
    network_mode: "service:nordvpn"
    image: "hauxir/rapidbay:latest"
    restart: always
    environment:
      - USER=<YOUR NORDVPN USERNAME/EMAIL>
      - PASS=<YOUR NORDVPN PASSSORD>
      - COUNTRY=<YOUR DESIRED COUNTRY e.g. Netherlands>
      - JACKETT_HOST=jackett.yourdomain.com
      - JACKETT_API_KEY=PLACEHOLDER_CHANGE_THIS_LATER

  caddy:
    links:
      - nordvpn
    volumes:
      - ./Caddyfile:/etc/Caddyfile
      - .caddy:/root/.caddy
    ports:
      - "80:80"
      - "443:443"
    image: "abiosoft/caddy"
```

Start RapidBay:
```bash
docker-compose up -d
```

Navigate to jackett.yourdomain.com, pick search indexers and get your API key.

Update the PLACEHOLDER_CHANGE_THIS_LATER above to the api key.

Again run

```bash
docker-compose up -d
```

All set!

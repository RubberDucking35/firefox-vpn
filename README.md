# firefox-vpn

Firefox in a container, with all its traffic routed through a VPN using [Gluetun](https://github.com/qdm12/gluetun).
If the VPN drops, Firefox has no Internet access (built-in kill switch).

Companion repo for the blog post: [Firefox derrière un VPN avec gluetun](https://www.rubberducking.fr/posts/gluetun/)

## Requirements

- Docker + Docker Compose
- A VPN subscription supported by Gluetun

## Usage

```bash
git clone https://github.com/RubberDucking35/firefox-vpn.git
cd firefox-vpn
cp .env.example .env   # then fill in your values
docker compose up -d
```

Open **https://localhost:3001** and accept the self-signed certificate.

## Configuration

| Variable | Description |
|---|---|
| `OPENVPN_USER` / `OPENVPN_PASSWORD` | OpenVPN credentials from your VPN provider |
| `VPN_COUNTRY` | Exit country, e.g. `Netherlands`, `Germany`, `Japan` |

To change country: edit `VPN_COUNTRY` in `.env`, then run `docker compose up -d` again.

## Notes

- **CyberGhost**: put `client.crt` and `client.key` in the `gluetun/` folder.
- Other providers: see the [Gluetun wiki](https://github.com/qdm12/gluetun-wiki).
- The web UI has no authentication and is bound to `127.0.0.1` only. Do not expose it.

# Harbor Hub

[Beacon](https://github.com/harbor-hub/beacon#readme) and [Pier](https://github.com/harbor-hub/pier#readme) together, run with [Kraken](https://github.com/kraken-hub/kraken).

Open `http://my-app.lh` in the browser for any container with a `beacon.host` label.

> Pier is needed where the host cannot reach container IPs (Docker Desktop on macOS and Windows, WSL2 from Windows). On Linux it is optional: without it, run Beacon alone as described in the [Beacon README](https://github.com/harbor-hub/beacon#readme).

## How it works

Beacon registers containers by their `beacon.host` label and serves the records to Pier. Pier's DNS stub answers `127.0.0.1` for `.lh`, and Pier forwards each request to the container.

```
browser → my-app.lh → 127.0.0.1      (Pier DNS stub)
        → Pier :80 / :443
        → 172.17.0.2:80              (container IP from Beacon)
```

## Installation

### 1. Start

```bash
kraken start --init ""
```

Containers: `beacon.harbor-hub`, `pier.harbor-hub`. Both are on the default `bridge` and on `kraken_net`, so Pier reaches containers on either network.

| Variable | Default | Service |
|---|---|---|
| `PIER_HTTP_LISTEN` | `127.0.0.1:80` | Pier HTTP |
| `PIER_HTTPS_LISTEN` | `127.0.0.1:443` | Pier HTTPS |
| `PIER_DNS_LISTEN` | `127.0.0.1:5153` | Pier DNS stub (UDP), `.lh` → `127.0.0.1` |
| `BEACON_DNS_LISTEN` | `127.0.0.1:5053` | Beacon DNS (UDP), `.internal` and `.lh` → container IP |

Set them in `.env.local` next to `kraken.yaml` or in the environment, e.g. `PIER_HTTP_LISTEN=127.0.0.1:8080`; `.env` lists all variables as commented examples.

### 2. Configure DNS

Send `.lh` to Pier's DNS stub (the port from `PIER_DNS_LISTEN`, default `5153`).

#### Linux (systemd-resolved)

```conf
# /etc/systemd/resolved.conf.d/lh.conf
[Resolve]
DNS=127.0.0.1:5153
Domains=~lh
```

```sh
sudo systemctl restart systemd-resolved
```

If another file in `resolved.conf.d` routes domains to a different local DNS server, use a separate link with `Domains=~lh`: see [Next to another local DNS server](https://github.com/harbor-hub/pier#next-to-another-local-dns-server).

#### Linux: container IPs directly (optional)

Beacon also answers `.internal` with the container IP, e.g. `mysql.my-app.internal` for a container labeled `beacon.host=mysql.my-app.internal`; on Linux the host reaches it directly.

Route `.internal` to Beacon (`BEACON_DNS_LISTEN`, default `5053`) on its own link, not in `resolved.conf.d` next to `lh.conf` (see [Next to another local DNS server](https://github.com/harbor-hub/beacon#next-to-another-local-dns-server) for why):

```ini
# /etc/systemd/network/10-beacon.netdev
[NetDev]
Name=beacon0
Kind=dummy
```

```ini
# /etc/systemd/network/10-beacon.network
[Match]
Name=beacon0

[Network]
# resolved uses a link for DNS only when it has a global-scope address;
# 192.0.2.53 is TEST-NET-1 (documentation range, never routed).
Address=192.0.2.53/32
DNS=127.0.0.1:5053
Domains=~internal
LinkLocalAddressing=no
ConfigureWithoutCarrier=yes
```

```bash
sudo systemctl enable --now systemd-networkd   # manages only beacon0; NetworkManager keeps the rest
sudo systemctl restart systemd-resolved
resolvectl status beacon0                      # Current Scopes: DNS, DNS Servers: 127.0.0.1:5053
getent hosts mysql.my-app.internal             # container IP, from Beacon
getent hosts my-app.lh                         # 127.0.0.1, still from Pier
```

#### macOS

```bash
sudo mkdir -p /etc/resolver
sudo tee /etc/resolver/lh <<EOF
nameserver 127.0.0.1
port 5153
EOF
```

#### Windows

NRPT rules cannot use a custom port, so publish the stub on port 53 (`PIER_DNS_LISTEN=127.0.0.1:53`), then in PowerShell as administrator:

```powershell
Add-DnsClientNrptRule -Namespace ".lh" -NameServer "127.0.0.1"
```

## Usage

```yaml
services:
  web:
    image: nginx
    labels:
      - "beacon.host=my-app.lh"

  app:
    image: my-app
    labels:
      - "beacon.host=api.my-app.lh"
      - "pier.upstream=3000"
```

```
http://my-app.lh       → web, port 80
http://api.my-app.lh   → app, port 3000
```

Beacon passes the `pier.*` labels to Pier; see [Pier usage](https://github.com/harbor-hub/pier#usage) for the labels.

## HTTPS

Without a certificate, Pier's `:443` serves `tls://` backends only. To terminate HTTPS in Pier, create a certificate with [mkcert](https://github.com/FiloSottile/mkcert) in `certs/` next to `kraken.yaml`:

```bash
mkcert -install
mkcert -cert-file certs/cert.pem -key-file certs/key.pem \
  my-app.lh "*.my-app.lh"
```

Browsers do not accept a wildcard directly under the top-level domain (`*.lh`), so add each app and its wildcard. Re-run the command when you add an app.

Then set the paths inside the container, in `.env.local` next to `kraken.yaml` or in the environment, and recreate Pier (`kraken rebuild pier.harbor-hub`):

```sh
PIER_HTTPS_CERT=/etc/pier/certs/cert.pem
PIER_HTTPS_KEY=/etc/pier/certs/key.pem
```

| Variable | Default | Description |
|---|---|---|
| `PIER_CERTS_DIR` | `./certs` | Host folder mounted read-only at `/etc/pier/certs` (`~` is not expanded: use a full path or `${HOME}/...`) |
| `PIER_HTTPS_CERT` | | Certificate path inside the container (empty = `tls://` backends only) |
| `PIER_HTTPS_KEY` | | Key path inside the container |

## Containers

A container that calls `https://my-app.lh` itself (an API call, an OAuth callback) must reach Pier, not `127.0.0.1`. Pier answers DNS on port `53` for containers: `.lh` with its own IP, every other name through the upstream resolvers. Point the container's DNS at Pier:

```yaml
services:
  app:
    image: my-app
    dns: container:pier.harbor-hub
```

Kraken resolves `container:pier.harbor-hub` when it creates the container. When Pier is recreated (`kraken rebuild harbor-hub`) and gets another IP, the container keeps asking the old one until it is recreated too. Give Pier a fixed IP on `kraken_net` to avoid that:

1. Set the subnet of `kraken_net` and keep dynamic IPs in its upper half, in `~/.kraken/env`:

```sh
KRAKEN_NET_SUBNET=172.20.0.0/16
KRAKEN_NET_IP_RANGE=172.20.128.0/17
```

> Kraken applies them only when it creates `kraken_net`. If it already exists, remove the containers on it (`kraken remove <app>` for every app, including `harbor-hub`) and the network (`docker network rm kraken_net`). If creating it fails with `Pool overlaps`, choose another free `/16` and adjust both values.

2. Set Pier's IP in the lower half, which Docker never hands out, in `.env.local` next to `kraken.yaml`, and recreate Pier (`kraken rebuild harbor-hub`):

```sh
PIER_IP=172.20.0.53
```

> `container:pier.harbor-hub` then always resolves to `172.20.0.53`; `dns: 172.20.0.53` works too.

| Variable | Default | Description |
|---|---|---|
| `PIER_IP` | | Pier's IP on `kraken_net` (empty = assigned by Docker); needs `KRAKEN_NET_SUBNET` |

## TCP

Forward a local port to a container by name, e.g. MySQL labeled `beacon.host=mysql.my-app.internal`:

```bash
kraken run -p 127.0.0.1:3306:3306 pier.harbor-hub -- tcp 3306=mysql.my-app.internal:3306
```

Then connect to `127.0.0.1:3306`. The name is looked up through Beacon on every connection (`PIER_TCP_RESOLVER`, default `beacon:53`), so the forward keeps working after the container gets a new IP. See [Pier TCP ports](https://github.com/harbor-hub/pier#tcp-ports) for more.

On Linux with `.internal` routed to Beacon ([container IPs directly](#linux-container-ips-directly-optional)), connect to `mysql.my-app.internal:3306` instead; no forward needed.

# RADIUS-EAP-IEEE8021X

A hardened Docker Compose setup for running **FreeRADIUS** configured for **IEEE 802.1X** network authentication using **EAP-TLS** (client certificate authentication without local user passwords).

## Repository Structure

```text
.
├── certs/
│   ├── ca_chain.pem                  # Certificate Authority chain used to verify client & server certs
│   ├── server.pem                    # RADIUS server public certificate
│   └── server.key                    # RADIUS server private key
├── raddb/                            # FreeRADIUS configuration directory mapped to /etc/raddb
│   ├── clients.conf                  # RADIUS clients (switches, access points, VPN gateways)
│   ├── mods-enabled/
│   │   └── eap                       # EAP-TLS & certificate path configuration
│   └── sites-enabled/
│       └── default                   # Main RADIUS virtual server (authorize & authenticate)
└── docker-compose.yml                # Hardened container definition
```

## Features

* **Certificate-Only Authentication (EAP-TLS):** Authenticates devices purely via client certificates signed by your CA (`certs/ca_chain.pem`)—no username or password lookups required.
* **Container Hardening:**
  * Runs as an unprivileged non-root user (`UID 101` / `freerad`).
  * Read-only root filesystem (`read_only: true`) and read-only configuration/certificate mounts (`:ro`).
  * Drops all Linux capabilities (`cap_drop: [ALL]`) and blocks privilege escalation (`no-new-privileges:true`).
  * Uses ephemeral in-memory `tmpfs` mounts for `/tmp`, `/var/run/freeradius`, and `/var/log/freeradius`.

## Prerequisites

* Docker and Docker Compose installed on the host.
* A valid PKI setup containing:
  * `./certs/ca_chain.pem`
  * `./certs/server.pem`
  * `./certs/server.key`

## Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com
cd RADIUS-EAP-IEEE8021X
```

### 2. Add Your Certificates
Place your server certificate, private key, and CA chain inside `./certs/`:

```bash
cp /path/to/ca_chain.pem ./certs/ca_chain.pem
cp /path/to/server.pem ./certs/server.pem
cp /path/to/server.key ./certs/server.key
```

### 3. Verify Certificate Paths in `./raddb/mods-enabled/eap`
Ensure the `tls-common` block in `./raddb/mods-enabled/eap` points to `/etc/raddb/certs/` inside the container:

```text
eap {
    default_eap_type = tls
    timer_expire = 60
    ignore_unknown_eap_types = no
    cisco_accounting_username_bug = no
    max_sessions = ${max_requests}

    tls-config tls-common {
        private_key_file = /etc/raddb/certs/server.key
        certificate_file = /etc/raddb/certs/server.pem
        ca_file = /etc/raddb/certs/ca_chain.pem
        check_crl = no
        cipher_list = "DEFAULT"
        ecdh_curve = "prime256v1"
    }

    tls {
        tls = tls-common
    }
}
```

### 4. Configure RADIUS Clients
Edit `./raddb/clients.conf` to define your Network Access Servers (switches, Wi-Fi access points, or VPN gateways) and their shared secrets:

```text
client ap-or-switch {
    ipaddr = 192.168.1.0/24
    secret = CHANGE_ME_STRONG_SECRET
}
```

### 5. Set Host File Permissions
Ensure the container's `freerad` user (`UID 101`) has read access to `./raddb` and `./certs` while keeping private keys locked down on the host:

```bash
sudo chown -R 101:101 ./raddb ./certs
sudo chmod 750 ./raddb ./certs
sudo find ./raddb -type f -exec chmod 640 {} +
sudo chmod 640 ./certs/server.key
sudo chmod 644 ./certs/server.pem ./certs/ca_chain.pem
```

### 6. Start the Service
Launch FreeRADIUS in detached mode:

```bash
docker compose up -d
```

## Troubleshooting & Logs

View runtime logs:

```bash
docker logs -f freeradius
```

To run FreeRADIUS in full foreground debug mode (`-X`), temporarily uncomment `command: ["-X"]` in `docker-compose.yml` and restart the container:

```bash
docker compose up -d
docker logs -f freeradius
```

## Ports

| Port | Protocol | Purpose |
| :--- | :--- | :--- |
| `1812` | UDP | RADIUS Authentication (IEEE 802.1X / EAP-TLS) |
| `1813` | UDP | RADIUS Accounting |

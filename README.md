# RADIUS-EAP-IEEE8021X

A hardened Docker Compose setup for running **FreeRADIUS** configured for **IEEE 802.1X** network authentication using **EAP-TLS** (client certificate authentication without local user passwords).

## Repository Structure

```text
.
├── certs/
│   ├── ca_chain.pem                  # Certificate Authority chain used to verify client & server certs (gitignored)
│   ├── server.pem                    # RADIUS server public certificate (gitignored)
│   └── server.key                    # RADIUS server private key (gitignored)
├── raddb/                            # FreeRADIUS configuration directory mapped to /etc/raddb
│   ├── clients.conf                  # RADIUS clients (switches, access points, VPN gateways)
│   ├── mods-enabled/
│   │   └── eap                       # EAP-TLS & certificate path configuration
│   └── sites-enabled/
│       └── default                   # Main RADIUS virtual server (authorize & authenticate)
├── .gitignore                        # Excludes private keys and certificate files
└── docker-compose.yml                # Hardened container definition
```

## Features

* **Certificate-Only Authentication (EAP-TLS):** Authenticates devices purely via client certificates signed by your CA (`certs/ca_chain.pem`)—no username or password lookups required.
* **Hardened Runtime:** Runs as an unprivileged user on a read-only root filesystem with dropped Linux capabilities.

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
Place your server certificate, private key, and CA chain inside `./certs/` (these files are ignored by `.gitignore`):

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
Edit `./raddb/clients.conf` and replace `<radius-client-shared-secret>` with your actual shared secret (see [Adding a RADIUS Client](#adding-a-radius-client-raddbclientsconf) below).

### 5. Apply Host Permissions & Start the Service
Apply the file permissions from the [Hardening](#hardening) section below, then launch FreeRADIUS in detached mode:

```bash
docker compose up -d
```

## Adding a RADIUS Client (`raddb/clients.conf`)

FreeRADIUS rejects requests from unknown IP addresses by default. Every Network Access Server (NAS)—such as a managed switch, Wi-Fi access point, or monitoring client—must be registered in `./raddb/clients.conf`.

### 1. Configure or Add a Client Block
By default, `./raddb/clients.conf` includes a client definition for `radiusmon-application`. Update `<radius-client-shared-secret>` and add additional `client` blocks as needed:

```text
client radiusmon-application {
	ipaddr		= 192.168.0.0/24
	shortname	= radiusmon-application
	secret		= <radius-client-shared-secret>
}

# Example: Additional switch or Wi-Fi access point
client switch-core-01 {
	ipaddr		= 192.168.10.2
	shortname	= switch-core-01
	secret		= <another-shared-secret>
}
```

* **`ipaddr`:** Single IPv4/IPv6 address or CIDR subnet of the authenticator sending RADIUS packets.
* **`shortname`:** Label used in FreeRADIUS logs to identify the client.
* **`secret`:** Shared secret configured identically on both FreeRADIUS and your client device. Generate a strong random string with `openssl rand -base64 32`.

### 2. Apply Changes
After updating `./raddb/clients.conf`, verify permissions and restart the container:

```bash
sudo chown 101:101 ./raddb/clients.conf
sudo chmod 640 ./raddb/clients.conf
docker compose restart freeradius
```

## Hardening

### Container Security Controls
The `docker-compose.yml` applies the following defense-in-depth restrictions:

* **Non-root execution (`user: "101:101"`):** Starts directly as the unprivileged `freerad` user.
* **Read-only filesystem (`read_only: true`):** Prevents runtime modifications to the container filesystem, paired with `:ro` volume mounts for `./raddb` and `./certs`.
* **Dropped capabilities (`cap_drop: [ALL]`):** Strips all Linux kernel capabilities.
* **Privilege escalation prevention (`no-new-privileges:true`):** Blocks processes from gaining elevated privileges via `setuid`/`setgid` binaries.
* **Ephemeral `tmpfs` mounts:** Isolates writable runtime directories (`/tmp`, `/var/run/freeradius`, `/var/log/freeradius`) in memory with `noexec` on `/tmp`.

### Host File Permissions
Lock down ownership and permissions on the host so only `root` and the container's `freerad` user (`UID 101`) can read configuration files and the server private key:

```bash
sudo chown -R 101:101 ./raddb ./certs
sudo chmod 750 ./raddb ./certs
sudo find ./raddb -type f -exec chmod 640 {} +
sudo chmod 640 ./certs/server.key
sudo chmod 644 ./certs/server.pem ./certs/ca_chain.pem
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

# RADIUS-EAP-IEEE8021X

A hardened Docker Compose setup for running **[FreeRADIUS/freeradius-server](https://github.com/FreeRADIUS/freeradius-server)** configured for **IEEE 802.1X** network authentication using **EAP-TLS** (client certificate authentication only).

## Repository Structure

```text
.
├── certs/                            # (Git-ignored) Local directory for CA, server cert, key (Authentication CA)
├── raddb/                            # FreeRADIUS configuration directory mapped to /etc/raddb (conf files)
│   ├── clients.conf                  # RADIUS clients (switches, access points, monitoring clients)
│   ├── radiusd.conf                  # RADIUS Deamon config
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
git clone https://github.com/thatacebreaker-beep/RADIUS-EAP-IEEE8021X
cd RADIUS-EAP-IEEE8021X
```

### 2. Add Your Certificates
Place your server certificate, private key, and CA chain inside `./certs/` (these files are ignored by `.gitignore`):

```bash
mkdir -p certs
chmod 700 certs

cp /path/to/ca_chain.pem ./certs/ca_chain.pem
cp /path/to/server.pem ./certs/server.pem
cp /path/to/server.key ./certs/server.key

# Lock down sensitive files
chmod 644 certs/*
```

### 3. Verify Certificate Paths in `./raddb/mods-enabled/eap`
Ensure the `tls-common` block in `./raddb/mods-enabled/eap` points to `/etc/raddb/certs/` inside the container:

## EAP-TLS Configuration (`./raddb/mods-enabled/eap`)

The `./raddb/mods-enabled/eap` file controls how FreeRADIUS handles Extensible Authentication Protocol (EAP) sessions and TLS certificate validation.

### Configuration Example

```text
eap {
    default_eap_type = tls
    timer_expire = 60
    ignore_unknown_eap_types = no
    cisco_accounting_username_bug = no
    max_sessions = \${max_requests}

    tls-config tls-common {
        private_key_file = /etc/raddb/certs/server.key
        certificate_file = /etc/raddb/certs/server.pem
        ca_file = /etc/raddb/certs/ca_chain.pem

        # Protocol & Cipher Hardening
        tls_min_version = "1.2"
        tls_max_version = "1.3"
        cipher_list = "ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256"
        cipher_server_preference = yes
        ecdh_curve = "secp384r1"

        # Certificate Revocation (CRL & OCSP)
        check_crl = no

        ocsp {
            enable = no
            override_cert_url = no
            url = "http://example.com/ocsp"
        }
    }

    tls {
        tls = tls-common
    }
}
```

### Parameter Breakdown

#### General EAP Settings
* **`default_eap_type = tls`:** Forces EAP-TLS (client certificate authentication) as the default authentication method. Legacy password-based methods (`peap`, `ttls`, `mschapv2`, `md5`) are omitted so FreeRADIUS will not fall back to username/password authentication.
* **`timer_expire = 60`:** Maximum time (in seconds) FreeRADIUS keeps an incomplete EAP handshake state in memory before discarding it.
* **`max_sessions = ${max_requests}`:** Caps concurrent EAP handshakes to match the server's `max_requests` limit, protecting memory during authentication bursts.

#### Certificate Files
* **`private_key_file`:** Path inside the container to the RADIUS server's private key (`/etc/raddb/certs/server.key`).
* **`certificate_file`:** Path inside the container to the RADIUS server's public certificate (`/etc/raddb/certs/server.pem`).
* **`ca_file`:** Path inside the container to the Certificate Authority chain (`/etc/raddb/certs/ca_chain.pem`) used to validate incoming client certificates.

#### TLS Versions & Ciphers
* **`tls_min_version` / `tls_max_version`:** Restricts handshakes to **TLS 1.2** and **TLS 1.3**, blocking deprecated protocols (SSLv3, TLS 1.0, and TLS 1.1). *(Note: Some legacy 802.1X supplicants only support up to TLS 1.2; keeping `tls_max_version = "1.3"` allows modern clients to use TLS 1.3 while maintaining TLS 1.2 compatibility.)*
* **`cipher_list`:** Controls which TLS 1.2 cryptographic suites OpenSSL is allowed to negotiate (TLS 1.3 ciphers are managed automatically by OpenSSL):
  * **`ECDHE-ECDSA` / `ECDHE-RSA`:** Enforces Elliptic Curve Diffie-Hellman Ephemeral key exchange, providing **Perfect Forward Secrecy (PFS)** so past traffic cannot be decrypted even if `server.key` is later compromised.
  * **`AES256-GCM` / `AES128-GCM` / `CHACHA20-POLY1305`:** Restricts encryption to modern Authenticated Encryption with Associated Data (AEAD) ciphers, removing weak algorithms such as `RC4`, `3DES`, `MD5`, and CBC-mode suites.
  * Using `DEFAULT` is also valid if you rely on your host OS OpenSSL crypto-policy, whereas an explicit list guarantees consistent cipher enforcement across container updates.
* **`cipher_server_preference = yes`:** Instructs FreeRADIUS to pick the strongest cipher from its own `cipher_list` rather than letting the connecting client choose.
* **`ecdh_curve`:** Passes curve names directly to OpenSSL for ECDHE key exchange (currently set to `"secp384r1"` in the example above). You can specify a single curve, a colon-separated list (e.g., `"X25519:prime256v1:secp384r1"`), or `""` for automatic OpenSSL negotiation:
  * **`prime256v1` (alias: `secp256r1` / NIST P-256):** The FreeRADIUS default; offers the broadest compatibility across legacy and modern enterprise clients.
  * **`X25519`:** Fast, modern Curve25519 key exchange preferred by most modern operating systems and TLS 1.3 clients.
  * **`secp384r1` (NIST P-384):** Higher-strength NIST curve commonly required in stricter government or enterprise crypto policies.
  * **`secp521r1` (NIST P-521):** Maximum-strength NIST curve (less common on embedded IoT/hardware supplicants).
  * **`X448`:** High-security Montgomery curve supported in TLS 1.3.
  * To list all named curves supported by OpenSSL inside the container, run: `docker exec 

#### OCSP (Online Certificate Status Protocol)
OCSP checks whether a client certificate has been revoked by querying your CA's OCSP responder in real time during the EAP-TLS handshake:

* **`enable = no` (Default / Offline PKI):**
  * FreeRADIUS validates client certificates solely against `ca_chain.pem` (signature and expiration date) without making outbound network requests.
  * **When to use:** Isolated networks, internal private CAs without an OCSP responder, or environments where FreeRADIUS does not have outbound HTTP access to the CA.
* **`enable = yes` (Real-Time Revocation Checking):**
  * FreeRADIUS extracts the Authority Information Access (AIA) OCSP URL from the client certificate and queries the responder before granting `Access-Accept`.
  * **`override_cert_url = no`:** Uses the OCSP URL embedded inside the client certificate. Set to `yes` if you want to force all queries to the static `url` parameter instead.
  * **`softfail = yes` (Optional):** If set to `yes` inside the `ocsp { ... }` block, FreeRADIUS still allows authentication if the OCSP server is unreachable. Keep it `no` (default) to fail closed when revocation status cannot be verified.

### 4. Configure RADIUS Clients (`./raddb/clients.conf`)
FreeRADIUS rejects requests from unknown IP addresses by default. Every Network Access Server (NAS)—such as a managed switch, Upstream Radius-proxy, Wi-Fi access point, or monitoring client—must be registered in `./raddb/clients.conf`.

Replace `<radius-client-shared-secret>` in `./raddb/clients.conf` and add additional `client` blocks as needed:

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

### 5. Start the Service
Launch FreeRADIUS in detached mode:

```bash
docker compose up -d
```

## Hardening

### Container Security Controls
The `docker-compose.yml` applies the following defense-in-depth restrictions:

* **Non-root execution (`user: "101:101"`):** Starts directly as the unprivileged `freerad` user.
* **Read-only filesystem (`read_only: true`):** Prevents runtime modifications to the container filesystem, paired with `:ro` volume mounts for `./raddb` and `./certs`.
* **Dropped capabilities (`cap_drop: [ALL]`):** Strips all Linux kernel capabilities.
* **Privilege escalation prevention (`no-new-privileges:true`):** Blocks processes from gaining elevated privileges via `setuid`/`setgid` binaries.
* **Ephemeral `tmpfs` mounts:** Isolates writable runtime directories (`/tmp`, `/var/run/freeradius`, `/var/log/freeradius`) in memory with `noexec` on `/tmp`.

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

## Recommended `.gitignore`

```gitignore
certs/
*.pem
*.key
.env
.env.*
raddb/clients.conf
*.log
*.pid

```

---

## License

JJB - raccoon-cloud.nl — see...  `Nah its free for all` no further details.

RADIUS-EAP-IEEE8021X

A hardened Docker Compose setup for running FreeRADIUS configured for IEEE 802.1X network authentication using EAP-TLS (client certificate authentication without local user passwords).

Repository Structure

Code tonen
Diagram-svg downloaden
Security Note: Never commit server.key or production RADIUS shared secrets (clients.conf) to a public repository. Add sensitive files to .gitignore and provide .example templates instead.

Features

• Certificate-Only Authentication (EAP-TLS): Authenticates devices purely via client certificates signed by your CA—no username/password lookups required.
• Container Hardening:
	• Runs as an unprivileged non-root user (UID 101 / freerad).
	• Read-only root filesystem (read_only: true) and read-only config/cert mounts (:ro).
	• Drops all Linux capabilities (cap_drop: [ALL]) and blocks privilege escalation (no-new-privileges:true).
	• Uses ephemeral in-memory tmpfs mounts for /tmp, /var/run/freeradius, and /var/log/freeradius.

Prerequisites

• Docker and Docker Compose installed on the host.
• A valid PKI setup containing:
	• certs/ca_chain.pem
	• certs/server.pem
	• certs/server.key

Quick Start


1. Add Your Certificates

Place your server certificate, private key, and CA chain inside the certs/ directory:
bash
cp /path/to/ca_chain.pem certs/ca_chain.pem
cp /path/to/server.pem certs/server.pem
cp /path/to/server.key certs/server.key
Wees voorzichtig met code.

2. Configure RADIUS Clients

Edit raddb/clients.conf to define your Network Access Servers (switches, Wi-Fi access points, or VPN gateways) and their shared secrets:
text
client ap-or-switch {
    ipaddr = 192.168.1.0/24
    secret = CHANGE_ME_STRONG_SECRET
}
Wees voorzichtig met code.

3. Set Host File Permissions

Ensure the container's freerad user (UID 101) has read access to the configuration and private key while keeping them locked down on the host:
bash
sudo chown -R 101:101 ./raddb ./certs
sudo chmod 750 ./raddb ./certs
sudo find ./raddb -type f -exec chmod 640 {} +
sudo chmod 640 ./certs/server.key
sudo chmod 644 ./certs/server.pem ./certs/ca_chain.pem
Wees voorzichtig met code.

4. Start the Service

Launch FreeRADIUS in detached mode:
bash
docker compose up -d
Wees voorzichtig met code.

Troubleshooting & Logs

View runtime logs:
bash
docker logs -f freeradius
Wees voorzichtig met code.
To run FreeRADIUS in full foreground debug mode (-X), temporarily uncomment command: ["-X"] in docker-compose.yml and restart the container:
bash
docker compose up -d
docker logs -f freeradius
Wees voorzichtig met code.

Ports


Port	Protocol	Purpose
1812
	UDP	RADIUS Authentication (IEEE 802.1X / EAP-TLS)
1813
	UDP	RADIUS Accounting

PortsExporteren naar Spreadsheets

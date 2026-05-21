# NightWatchGuard (SOMNI-Guard)

Educational sleep-monitoring prototype with a secure Raspberry Pi 5 gateway
and a Pico 2 W sensor node. The gateway runs a Flask + gunicorn dashboard with
mandatory two-factor authentication, threshold-based clinical alerts, a
live multi-patient monitor, full patient / device / audit management, and a
TLS + HMAC + replay-protected REST API for telemetry ingestion.

**Repo:** https://github.com/Ronit-Grover/NightWatchGuard

## Team

| Name | Role |
|---|---|
| Ronit Grover | Security Architecture, Backend |
| Kailash Prasad | Firmware & Pico Integration |
| Krishita Choksi | Gateway & Dashboard |
| Rob Moretz | Testing & Documentation |

## Quick install (gateway)

```bash
git clone https://github.com/Ronit-Grover/NightWatchGuard.git
cd NightWatchGuard
sudo bash scripts/setup_gateway_pi5.sh
```

> **All install, configuration, security and operator documentation lives
> in one place: [GUIDE.md](GUIDE.md).**

## Generating TLS certificates

The `certs/` directory is excluded from version control. Before running the
gateway, generate self-signed certs with:

```bash
cd somniguard_gateway/certs
# CA
openssl ecparam -name prime256v1 -genkey -noout -out ca.key
openssl req -new -x509 -key ca.key -out ca.crt -days 3650 -subj "/CN=SomniCA"

# Server
openssl ecparam -name prime256v1 -genkey -noout -out server.key
openssl req -new -key server.key -out server.csr -subj "/CN=somni-gateway"
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out server.crt -days 365

# Pico client
openssl ecparam -name prime256v1 -genkey -noout -out pico_client.key
openssl req -new -key pico_client.key -out pico_client.csr -subj "/CN=pico-client"
openssl x509 -req -in pico_client.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out pico_client.crt -days 365
cat pico_client.crt ca.crt > pico_gateway_cert.pem
```

---

⚠️ Educational prototype — **not** a clinically approved medical device.

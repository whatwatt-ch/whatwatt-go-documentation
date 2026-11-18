---
title: Provision Payload
category: concepts
tags:
- provision_payload
difficulty: beginner
device_compatibility:
- WW_Go_1.2
- all
last_verified: '2025-10-07'
---

# Provision Payload

Use `/api/v1/mqtt/settings` to configure MQTT over TLS on whatwatt Go. See
[MQTT Client Configuration](../30-mqtt/mqtt-client.md) for the full list of settings
and [Generate ECDSA-P256 Certificate Chain](tls-ca-ecc.md) for the lab certificates.

## Certificate fields and format

| JSON field | Content |
| ---------- | ------- |
| `broker.certificate` | PEM certificate of the CA trusted to verify the broker. Supply it for a private CA. For a self-signed broker certificate, supply that certificate as the trust anchor. The device uses its built-in CA bundle when no custom certificate is configured. |
| `client.certificate` | The device's PEM X.509 certificate for mutual TLS. Append any required intermediate certificates after the device certificate, in issuer order. Keep the root CA in the broker's trust store. |
| `client.key` | The matching PEM private key. For example, an unencrypted P-256 key can use `BEGIN EC PRIVATE KEY` or `BEGIN PRIVATE KEY`. |
| `client.key_password` | Passphrase for an encrypted private key. Supply it with the key. Leave it unset for an unencrypted key. |

For TLS with broker verification only, omit the client credentials from a new
configuration. For mutual TLS, configure both the client certificate and its
matching key. The CA that issues the broker certificate can differ from the CA
the broker uses to verify the client.

Use PEM text, including each `-----BEGIN` and `-----END` line and the line breaks.
Convert binary DER certificates or extract PEM files from a PKCS#12 (`.p12` or
`.pfx`) bundle before preparing the request. File extensions such as `.crt`
and `.cer` can refer to either PEM or DER.

Enter each PEM as a JSON string. A JSON serializer turns line breaks into
`\n` escapes in the request. A double-escaped `\\n` becomes literal text
after JSON decoding and can prevent the device from reading the PEM.

## Check the certificates on the host

Run these commands with the actual files you intend to upload. The example
uses `ca.crt` for the broker CA and `whatwatt.crt` and `whatwatt.key` for
the device credentials.

### Read the files and check the key pair

```bash
openssl x509 -in ca.crt -noout -subject -issuer -dates
openssl x509 -in whatwatt.crt -noout -subject -issuer -dates
openssl x509 -in whatwatt.crt -pubkey -noout -out cert-public.pem
openssl pkey -in whatwatt.key -pubout -out key-public.pem
cmp cert-public.pem key-public.pem
```

Each OpenSSL command should succeed. For an encrypted key, enter the passphrase
you plan to send as `client.key_password`. The two public key files should be
identical. `cmp` prints nothing when they match. In PowerShell, compare
their hashes with `Get-FileHash cert-public.pem,key-public.pem`.

### Check the client certificate chain

Use the CA trusted by the broker for **client** authentication. In the lab
setup, the same `ca.crt` issues both certificates. If your broker trusts a
different client CA, use that CA file here.

```bash
openssl verify -purpose sslclient -CAfile ca.crt whatwatt.crt
```

Expect `whatwatt.crt: OK`. If intermediates are involved, add
`-untrusted client-intermediates.pem` before the client certificate filename.
This check covers the chain, validity dates, and TLS client purpose.

If OpenSSL succeeds but the device rejects the upload, inspect each certificate
in the uploaded PEM files with `openssl x509 -in certificate.pem -noout -text`.
Run the command on one certificate at a time. A critical X.509 extension that
the device cannot process, such as Name Constraints in a CA certificate, can
cause a rejection even when OpenSSL accepts the chain.

### Test TLS and MQTT with the broker

Use the hostname and port you plan to put in the device's MQTT URL.

```bash
openssl s_client -connect broker.example.com:8883 \
  -servername broker.example.com -verify_hostname broker.example.com \
  -CAfile ca.crt -verify_return_error \
  -cert whatwatt.crt -key whatwatt.key
```

For mutual TLS with client intermediates, give `-cert` the device certificate
and add `-cert_chain client-intermediates.pem`. For broker verification
only, omit `-cert` and `-key`. When connecting by IP, replace `-verify_hostname`
with `-verify_ip` and the IP address listed in the certificate. Omit
`-servername` for an IP-only listener. Expect `Verify return code: 0 (ok)`
and check for any TLS alert.

Then run the [MQTT client test](quick-subscribe.md) from the same network as the
device. A successful MQTT CONNECT produces an accepted CONNACK. Check the broker
log for authentication and topic permissions if the test fails. OpenSSL and
the desktop MQTT client can accept certificate or key formats that the device
cannot load. A host test also uses the host's network access and clock.

## Sample configuration file

Save this example as `mqtt-template.json` and adjust the broker URL, client ID,
and publish settings. It uses the IP-only lab broker from this guide.
For a broker with a matching DNS name in its certificate, use that name
in the URL and set `skip_cn_check` to `false`.

```json
{
  "enable": true,
  "url": "mqtts://192.168.99.186:8883",
  "skip_cn_check": true,
  "client_id": "whatwatt-001",
  "publish": {
    "topic": "lab/energy/whatwatt-001",
    "template": "{ \"P_In\": ${1_7_0}, \"P_Out\": ${2_7_0} }"
  },
  "broker": {
    "certificate": "-----BEGIN CERTIFICATE-----\n...broker CA...\n-----END CERTIFICATE-----\n"
  },
  "client": {
    "certificate": "-----BEGIN CERTIFICATE-----\n...client certificate...\n-----END CERTIFICATE-----\n",
    "key": "-----BEGIN EC PRIVATE KEY-----\n...client private key...\n-----END EC PRIVATE KEY-----\n"
  }
}
```

## Build and measure the request body

Save this as `prepare_mqtt.py` and run `python prepare_mqtt.py` next to the
template and PEM files. It replaces the example strings, preserves PEM line
breaks in the decoded JSON, and checks the exact request size.

```python
import json
from pathlib import Path

settings = json.loads(Path("mqtt-template.json").read_text(encoding="utf-8"))
settings["broker"]["certificate"] = Path("ca.crt").read_text(encoding="ascii")
settings["client"]["certificate"] = Path("whatwatt.crt").read_text(encoding="ascii")
settings["client"]["key"] = Path("whatwatt.key").read_text(encoding="ascii")

body = json.dumps(settings, separators=(",", ":")).encode("utf-8")
if len(body) > 8191:
    raise SystemExit(f"Request body is {len(body)} bytes. The limit is 8191.")
Path("mqtt.json").write_bytes(body)
print(f"mqtt.json: {len(body)} bytes")
```

If the key is encrypted, include its passphrase under `client.key_password`
in the template before running the script. Keep files containing the private
key or passphrase in a restricted working directory.

## Upload configuration

Use POST to replace the full MQTT configuration. The example applies to a
device with no Web UI password. If a password is set, use
[HTTP Digest authentication](../90-appendix/digest-cheatsheet.md). Upload over a
trusted management network because the HTTP body contains the private key.

```bash
curl --include -X POST http://192.168.99.176/api/v1/mqtt/settings \
  -H "Content-Type: application/json" \
  --data-binary @mqtt.json
```

Use PUT with the same URL and headers for a partial update. To rotate mutual
TLS credentials, send the new `client.certificate` and `client.key` together.
Include `client.key_password` for an encrypted key or set it to `null` when
replacing an encrypted key with an unencrypted one. To remove mutual TLS
credentials, send the following body with PUT.

```json
{
  "client": {
    "certificate": null,
    "key": null,
    "key_password": null
  }
}
```

## Verify configuration

A successful POST or PUT returns the saved settings. You can also read them
back with GET.

```bash
curl http://192.168.99.176/api/v1/mqtt/settings
```

Confirm the broker URL and client ID. When configured, the private key and its
passphrase are represented by `client.key_len` and `client.key_password_len`.
These lengths confirm that values are present. Check the broker log for the
result of the device's connection attempt.

## Troubleshoot an upload or connection failure

| Result | What to check |
| ------ | ------------- |
| `400 Bad Request` with an empty body | Check that the body is a JSON object with the correct field types and complete PEM strings. Look for double-escaped line breaks, corrupt PEM, unsupported encodings or critical certificate extensions, a missing or incorrect key passphrase, or a missing or mismatched certificate/key pair. If these checks pass, read back the settings and check the device log if available. |
| `500 Internal Server Error` | Check the byte count of the complete HTTP request body. A body over 8,191 bytes can return this status. Use compact JSON and keep the certificates needed for verification. A failure to read the request body can also return this status. |
| `200 OK` but the device fails to connect | Check `enable`, the device license, DNS and port reachability, the broker hostname and trust chain, certificate dates and the device clock, and client authentication. Read the broker log for the TLS handshake or MQTT CONNECT result. If the device connects but cannot publish, check the topic permissions. |

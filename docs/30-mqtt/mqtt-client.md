---
title: MQTT Client Configuration
category: concepts
tags:
- mqtt
- configuration
- client
last_verified: '2025-11-26'
---

# MQTT Client Configuration

The device can connect to an MQTT broker using the built-in client. Both
unencrypted (`mqtt://`) and TLS encrypted (`mqtts://`) connections are supported.

!!! warning "Requires Plus license"
  The built-in MQTT client requires an active Plus or higher license.
  On `FREE` devices the `/api/v1/mqtt/settings` endpoint remains available for
  configuration, but the client stays stopped and no data is published.

!!! note "Publish Condition"
    The device publishes measurement values only when a meter is connected.

## Configuration Endpoint

| Endpoint              | `/api/v1/mqtt/settings` |
| --------------------- | ---------------------- |
| Method                | GET, POST, PUT         |
| Response content type | application/json       |

## Settings Object Fields

| Field                | Type    | Default      | Range                                         | Remarks |
| -------------------- | ------- | ------------ | --------------------------------------------- | ------- |
| `.enable`            | boolean | false        |                                               | Enables or disables the MQTT client. |
| `.url`               | string  | empty string | 0..127, starts with `mqtt://` or `mqtts://`   | `mqtt` – not encrypted TCP; `mqtts` – encrypted TLS. |
| `.username`          | string  | empty string | 0..127                                        | Unique client username. |
| `.password`          | string  | empty string | 0..127                                        | Not returned on GET; instead `password_len` shows length (0 = not set). |
| `.client_id`         | string  | empty string | 0..63                                         | Must be unique per broker; duplicate IDs cause prior session disconnect. |
| `.skip_cn_check`     | boolean | false        |                                               | Skips certificate Common Name validation. |
| `.publish.topic`     | string  | empty string | 0..127                                        | Target topic for published messages. Leading and trailing whitespace is stripped on save; embedded control characters (e.g. tab) must be avoided as they produce invalid MQTT topics. |
| `.publish.template`  | string  | empty string | 0..1023                                       | Payload template (text; often JSON). Sent verbatim; may contain any characters including whitespace and tabs. |
| `.broker.certificate`| string  | null         | Up to 3,999 ASCII bytes, including line breaks | One or more complete PEM CA certificates concatenated in one string for verifying the broker. A custom list replaces the built-in CA bundle. If omitted from a new configuration, the device uses the built-in bundle. |
| `.client.certificate`| string  | null         |                                               | Client certificate in PEM for mutual TLS. Put the client certificate first, followed by any intermediate certificates. |
| `.client.key`        | string  | null         |                                               | Client private key (PEM). Not returned on GET; `key_len` reports length. |
| `.client.key_password` | string | null        | 0..255                                        | Password for encrypted private key; not returned on GET (`key_password_len`). |

!!! note "Payload Size Limit"
    The complete POST or PUT request body can be up to 8,191 bytes on firmware 2.8.6
    and 32,767 bytes on firmware 2.11.2. The combined `broker.certificate` PEM text
    can be up to 3,999 ASCII bytes in both versions. See
    [Request size limits](../40-secure-mqtt/provision-payload.md#request-size-limits).

## Example Response (GET)

```json
{
  "enable": false,
  "url": "mqtts://broker.example.com",
  "username": "demo",
  "client_id": "device123",
  "skip_cn_check": false,
  "publish": {
    "topic": "test",
    "template": "{\n  \"P_In\": ${1_7_0},\n  \"P_Out\": ${2_7_0},\n  \"E_In\": ${1_8_0},\n  \"E_Out\": ${2_8_0},\n  \"Meter\": {\n    \"DateTime\": \"${meter.date_time}\"\n  },\n  \"Sys\": {\n    \"Id\": \"${sys.id}\"\n  }\n}"
  },
  "password_len": 0
}
```

## Updating Configuration

- POST full object to replace entire configuration.
- PUT partial object to update specific fields (existing secret values retained).
- Set `broker.certificate` to `null` to restore the built-in CA bundle.
  To remove mutual TLS credentials, set `client.certificate`, `client.key`, and
  `client.key_password` to `null` in the same PUT.
- Reporting period (default 30 s) stretches if meter reports less frequently;
  adjustable in **MQTT > Publish Interval (seconds)**.

For [broker CA rotation](../40-secure-mqtt/provision-payload.md#multiple-broker-cas-and-ca-rotation),
upload the old and new CA certificates together before switching the broker certificate.
For PEM formatting, client credential rotation, and upload examples, see
[Provision Payload](../40-secure-mqtt/provision-payload.md).

## Template & Variables

See [MQTT Template](template.md) for the full variable list, examples, and guidance on quoting and substitution.

!!! note "Tips"
    - Treat missing fields as unavailable; don’t assume zero means present.
    - Quote text variables, don’t quote numeric variables in templates.
    - Shortly after power‑on some values may be `null` or empty until available.

## Troubleshooting

### The certificate settings request fails

POST and PUT can return `400 Bad Request` with an empty body. Check the JSON and
field types, the PEM encoding, and whether the client certificate and its private
key match. A missing client certificate or key, a missing or incorrect key
passphrase, and an unsupported certificate or key format can also cause this response.
A body over the [firmware-specific limit](../40-secure-mqtt/provision-payload.md#request-size-limits)
can produce `500 Internal Server Error`. An oversized CA list or insufficient free storage
can also prevent the settings from being saved.

Run the [host checks](../40-secure-mqtt/provision-payload.md#check-the-certificates-on-the-host)
before uploading. A successful settings response confirms the save. Check the
broker log for the separate TLS and MQTT connection result.

### `malformed packet` disconnect around the publish interval

If the broker logs a `malformed packet` disconnect shortly after `CONNACK` —
typically just before the first publish cycle (≈ 30 s after connect) — while
other clients on the same broker work fine, the configured `.publish.topic`
most likely contains an invalid character.

**Cause:** MQTT forbids control characters (tab `\t`, newline `\n`, carriage
return `\r`, NUL, …) inside topic names. A topic such as `"\tzevplus/..."`
(left over from a copy‑paste typo) is sent to the broker and rejected as a
malformed PUBLISH. Leading and trailing whitespace is stripped on save, but
embedded control characters are not removed and must be avoided.

**Fix:** Edit the MQTT settings and re-enter the topic as plain text without
any leading/embedded whitespace, e.g. `zevplus/c0001/wwg/meter`, then save.

**Verification:**

- The broker log should show `Client <id> ... disconnected: malformed packet.`
  within ~30 s of `Sending CONNACK`.
- Re-open the settings and confirm `.publish.topic` no longer starts with a tab
  or space.
- Other clients (e.g. `mosquitto_sub -t '<topic>'`) must be able to receive the
  published payload once the topic is clean.

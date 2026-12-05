---
title: Where Agents Send Data
description: The two ways telemetry reaches MindOps (direct OTLP ports or HTTPS behind the reverse proxy), how to tell which one you have, and how to allow a new network.
sidebar:
  order: 3
---

Every example in these docs sends data to a MindOps address. Which address, which protocol, and whether you need a certificate depends on **how your MindOps was installed**. This page defines the two cases once; the other pages point here.

Throughout the docs, `<mindops-address>` means the host name or IP address that your MindOps administrator gives you.

## The two cases

| | **A. Direct OTLP ports** | **B. Behind the MindOps reverse proxy** |
|---|---|---|
| Typical install | [Docker Standalone](/mindops-docs/install/docker-standalone/) or [Linux (native)](/mindops-docs/install/linux/) on a trusted network | The packaged deployment with the Caddy proxy in front |
| Agent sends to | `http://<mindops-address>:4317` (gRPC) or `:4318` (HTTP) | `https://<mindops-address>` (port 443, OTLP over HTTP) |
| Ports 4317 / 4318 | Open to your network | Published on `localhost` of the MindOps server only |
| Authentication | None (no ingestion key) | None, but only **allowed networks** may send |
| Encryption | Plain text, so use only on a trusted network | TLS; if the certificate is from a private CA, agents need the CA file |
| Typical failure | Connection refused (firewall) | `403`, or a certificate error |

In case B the proxy accepts OTLP on the standard paths `/v1/traces`, `/v1/metrics` and `/v1/logs`, and OTLP/gRPC by content type. Data flows **out** from your servers to MindOps; the monitored servers open no new inbound port.

:::caution[Why case B restricts who can send]
OTLP has no client authentication. Anyone who can reach the endpoint could forge logs, metrics, or security events. The proxy therefore accepts telemetry only from the networks listed in `MINDOPS_OTLP_ALLOW`. The default is the private address ranges; every other address receives `403`.
:::

## Check which case you have and whether you may send

From the server you want to monitor, run:

```bash
curl -s -o /dev/null -w 'HTTP %{http_code}\n' --max-time 10 \
  -X POST https://<mindops-address>/v1/logs \
  -H 'Content-Type: application/json' -d '{}'
```

| Result | Meaning | What to do |
|---|---|---|
| `HTTP 200` | Case B, reachable, certificate trusted, your address is allowed | Continue with the agent install |
| `HTTP 403` | Case B, but your server's address is **not in the allowed list** | Ask the MindOps administrator to [allow your network](#allow-a-new-network) |
| `curl: (60) SSL certificate problem` | Case B with a private CA | Get the CA file and re-run with `--cacert <ca-file>` (see below) |
| `curl: (7) Failed to connect` or a timeout | A firewall blocks the path, or the address or port is wrong | Open outbound TCP 443 (case B) or 4317/4318 (case A) to the MindOps server |

For case A, test the port instead:

```bash
curl -s -o /dev/null -w 'HTTP %{http_code}\n' --max-time 10 \
  -X POST http://<mindops-address>:4318/v1/logs \
  -H 'Content-Type: application/json' -d '{}'
```

`HTTP 200` means the collector accepted an empty request.

## Private CA certificates (case B)

When MindOps uses a certificate issued by your organization's private CA, each agent needs the CA certificate to trust it.

1. Get the CA file (`mindops-ca.crt`) from your MindOps administrator, **together with its fingerprint**, through a channel you trust.
2. Check that the file matches:

   ```bash
   openssl x509 -in mindops-ca.crt -noout -subject -fingerprint -sha256
   ```

   The `SHA256 Fingerprint` must equal the one the administrator gave you. If it differs, **stop**: do not install the file.
3. Reference it in the agent's exporter:

   ```yaml
   exporters:
     otlp_http/mindops:
       endpoint: https://<mindops-address>
       tls:
         ca_file: /etc/otelcol-contrib/mindops-ca.crt
   ```

If the certificate comes from a publicly trusted CA, leave `ca_file` out.

:::note[The address must match the certificate]
The certificate is valid for the name it was issued for. If it was issued for an IP address, use that IP; if for a host name, use that exact name. Otherwise the agent logs `x509: certificate is valid for ..., not ...`.
:::

## Allow a new network

This is done by the **MindOps administrator**, on the MindOps server. Set `MINDOPS_OTLP_ALLOW` to a space-separated list of networks (CIDR notation) or to `private_ranges`, for example:

```text
MINDOPS_OTLP_ALLOW=192.168.112.0/24 10.20.0.0/16
```

Then restart the proxy so it reads the new value. Check from a monitored server with the `curl` test above: `HTTP 403` must change to `HTTP 200`.

:::tip[Plan the networks first]
Collect the address ranges of all servers you will monitor before installing the first agent. One missed range shows up as `403` on that server only.
:::

## Next step

Install the agent: [Install the Agent on a Linux Server](/mindops-docs/collection-agents/linux-agent/).

# Lab 09A — Prepare a Collector and Trace Backend on the Host

**Time:** 60–120 minutes. **Prerequisites:** Docker daemon and free host capacity; AKS and Tailscale are not required. This prepares for Labs 09B and 10 and avoids a circular dependency. Pin supported versions, use synthetic data, and limit local volumes.

## Goal and requirements

1. Run an OpenTelemetry Collector and an OTLP-compatible trace backend on the host using Docker Compose or local Kubernetes. Bind the UI and OTLP to `127.0.0.1` for local testing. Record ports, protocols, versions, data paths, retention, and resource requirements. Do not expose endpoints publicly or store credentials in Git.
2. Configure the Collector with an OTLP receiver, suitable memory limiter/batch processor, and exporter to the backend. The receiver and exporter must be included in `service.pipelines.traces`. Send a synthetic span from a local client using a compatible tool or sample app, then find it in the UI. Record the trace ID and time.
3. Deliberately set an incorrect exporter address, inspect Collector logs and backend status, then fix it and send a new trace. Do not print sensitive payloads.
4. Only when you start Lab 09B, change the bind/firewall configuration to let a tailnet proxy reach the Collector. Identify whether Tailscale runs on Windows or WSL, the Docker network namespace, actual address, TLS, and ACLs. Do not assume a localhost bind or `kubectl port-forward` lets an AKS Pod reach the host.

## Hints by level

- **Hint 1:** The Collector does not store traces by itself; it needs a receiver → processor → exporter and a compatible backend. Docker host loopback differs from container loopback.
- **Hint 2:** Read [Collector configuration](https://opentelemetry.io/docs/collector/configuration/). Start with one OTLP receiver and an OTLP-capable backend. Confirm the gRPC/HTTP protocol and port for the exact version.
- **If something fails:** Check `docker compose ps`, container logs without credentials, port binding, receiver pipeline, and exporter connectivity. Check host disk/RAM; do not start many components at once if resources are limited.

## Completion, verification, and pausing

PASS when the backend contains one synthetic trace with an ID and timestamp, configuration/version are recorded, and no public port is exposed. Configuration alone does not prove traces were received. At the end of the session, stop Compose/local Kubernetes and keep configuration and volumes according to the retention plan; local data may be lost if the volume is deleted. Do not include passwords/tokens in evidence.

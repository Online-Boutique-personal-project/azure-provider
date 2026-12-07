# Lab 10 — Observability on the Host Connected to AKS

**Time:** 3–5 hours. **Prerequisites:** Labs 05, 06, 09, and 09B; Docker host and Online Boutique on AKS. **Cost:** Host resources, AKS, and network traffic; Azure PVCs, public endpoints, or managed backends may incur charges. Start one component at a time according to host capacity.

## Architecture and network requirements

~~~text
Host: Prometheus -> pull through localhost port-forward/API -> AKS metrics
Host: Grafana -> Prometheus + local trace backend
AKS app -> OTLP -> local Collector -> local trace backend
~~~

The local metrics → AKS flow may use `kubectl port-forward`, which binds only to localhost and requires the session to remain active. Port-forward does not automatically discover every Pod and ends if the selected Pod disappears. Node/Pod metrics require a real metrics source and appropriate access; metrics-server/`kubectl top` does not automatically provide a Prometheus scrape endpoint with the same meaning. Choose and prove each target instead of assuming coverage.

Traces flow in the **AKS → host** direction. Port-forward does not let AKS call localhost on your machine. Use a Tailscale egress proxy and tailnet policy from [Lab 09B](09b-tailscale.md) as a private route to the host OTLP endpoint, with appropriate routing/DNS, firewall, TLS, and authentication. Do not expose OTLP publicly for testing. If private connectivity is not available, stop the end-to-end trace criterion, test the Collector/backend with a host app, and mark an AKS trace NOT CHECKED. You may use a Collector inside AKS as a temporary gateway after designing a safe path, but that Pod still consumes Azure resources.

## Requirements

1. Create a telemetry table: source, protocol, connection direction, storage location, identity, retention, estimated host/cost requirements, and host-offline limits. Use synthetic data; do not collect secrets/PII. Check free CPU/RAM/disk first and stop services when idle.
2. Run Prometheus and Grafana on the host with Docker Compose or local Kubernetes, using pinned versions. Bind the UI to localhost; do not create an Azure public IP. Choose AKS targets that have real metrics, use a limited forward and required authentication. Create a minimal dashboard with target up, one meaningful workload metric, and Pod restarts/CPU/memory when a suitable source exists. Record PromQL, units, and time range. Keep retention short and storage limited; a local volume is not a backup.
3. Run a small OTel Collector and trace backend on the host (Docker/local cluster). Read `src/frontend/main.go`: tracing conditions, actual Collector address, protocol, and sampler. After establishing private AKS-to-host connectivity, configure the exporter and Collector trace processing; send a request and verify trace ID and parent/child spans across services. If the backend is not instrumented, instrument it on a lab branch or record that only a frontend span exists. The Collector does not instrument the application by itself.
4. Create an alert based on a real signal. Deliberately break the Collector endpoint or stop the forward, observe and recover; distinguish an app failure from a telemetry-path failure. If adding Loki, run it locally after checking resources, limiting retention, and avoiding high-cardinality labels. Do not print sensitive telemetry.
5. Turn off the host briefly and observe missing telemetry or queue/drop behavior based on your configuration. Turn it back on and record recovery. Do not claim missing data was automatically backfilled.

## Verification

Share configuration without secrets, Git revision, targets, queries, and request time. Check local containers/Pods, bind address, route, API role, protocol configuration, and dashboard/trace evidence. Call it a distributed trace only when the same trace ID and parent/child relationships are visible. Without a private tunnel or access to the host, mark end-to-end tracing NOT CHECKED. Azure CLI alone cannot prove telemetry; local and Kubernetes evidence is required.

## Cleanup

Stop containers/forwards/tunnels and protect local volumes. If an agent/collector was deployed to AKS, delete it within the lab scope; check for remaining Azure resources and disks. The local host is a learning setup, not HA, and observability is unavailable while the host is off. See [OTel gateway deployment](https://opentelemetry.io/docs/collector/deploy/gateway/), [kubectl port-forward](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/), and [Prometheus storage](https://prometheus.io/docs/prometheus/latest/storage/).

## Default metrics source for this lab

Start with one `kube-state-metrics` replica in AKS to read Kubernetes object state (for example, Pod restarts) through the Kubernetes API. Install it separately with the required read permissions, ClusterIP, and low resource requests. Use `kubectl port-forward` from the host to its Service and configure local Prometheus to scrape `127.0.0.1:<port>` in the same network namespace. If Prometheus runs in a Docker bridge, `127.0.0.1` inside that container is not the host's localhost: choose an appropriate local network configuration without binding publicly, and verify reachability from the Prometheus container itself.

Initial criteria: target `up`, a restart metric for a lab Pod, and one graph; test with an authorized synthetic workload restart. kube-state-metrics does not measure CPU/RAM usage. For CPU/RAM, begin with `kubectl top` through metrics-server for learning/inspection. For Prometheus graphs, add a compatible resource-metrics source (for example, kubelet/cAdvisor or a correctly configured collector) with TLS/RBAC, and verify its version. Do not treat metrics-server as a drop-in scrape endpoint. A single forwarded target does not prove coverage of every node. Forwarding may break when a Pod changes; monitor and restart it.

## Updated dependency sequence

1. Complete [Lab 09A](09a-observability-setup.md) to prepare a local Collector/backend and synthetic trace.
2. Complete [Lab 09B](09b-tailscale.md) to test the AKS → host path with a debug Pod.
3. Practice host → AKS metrics as above; configure the frontend and verify a real Online Boutique trace. Collector/backend configuration and protocols must match at both ends. Without backend spans, do not call it a distributed trace.

References: [kube-state-metrics](https://github.com/kubernetes/kube-state-metrics), [metrics-server](https://github.com/kubernetes-sigs/metrics-server), and [Collector configuration](https://opentelemetry.io/docs/collector/configuration/).

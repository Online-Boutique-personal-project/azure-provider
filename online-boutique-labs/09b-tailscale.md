# Lab 09B — Connect AKS to a Host Collector with Tailscale

**Time:** 2–3 hours. **Order:** after Labs 05 and 09A, before the integration portion of Lab 10; it can run in parallel with Lab 09. **Goal:** Send OTLP from an AKS workload to the host through a controlled private path. **Cost:** The operator and proxy run as AKS Pods; check node resources and [Tailscale plans/limits](https://tailscale.com/pricing), including tagged/ephemeral devices, before enabling them. No new Azure VPN Gateway or public LoadBalancer is required.

## Architecture

~~~text
AKS: frontend -> Kubernetes Service -> Tailscale egress proxy
                                             | encrypted tailnet
Host: Tailscale interface -> firewall -> Collector OTLP -> local trace backend
~~~

The tailnet is only one part of the trust boundary. An internal Service and NetworkPolicy restrict which workloads can reach the proxy; tailnet policy allows only the proxy identity to reach the host identity on the selected OTLP port. Check the host firewall and Collector TLS/authentication if supported by the tool versions. Do not assume the tailnet proves the identity of a Kubernetes workload or protects data after it reaches the host.

## Before you begin

- AKS and `kubectl` must work; the host needs Tailscale, Docker, and a local Collector. You need permission to manage tailnet policies and install the operator in the cluster. Never share OAuth secrets, auth keys, or tokens in chat/Git.
- Check the Tailscale plan, device count, and runtime; review CPU/RAM for the operator, proxy, and Collector. Azure resources continue to incur costs according to their configuration even when using a tailnet.
- Determine whether Tailscale runs on Windows or WSL/Linux, the Collector bind address, and the route to its container. If it binds to localhost, the AKS proxy cannot reach it directly. Bind only the required interface/address and restrict the firewall; avoid binding every interface to the Internet.
- Determine the actual protocol used by the frontend/exporter (gRPC/HTTP) and port. For example, OTLP/gRPC often uses 4317, but verify your configuration. Use synthetic data; do not send secrets or PII.

## Requirements

1. Create a personal tailnet and connect the host. Record the device type and Tailscale IP/name in private notes; do not publish login details. Check the host interface, route, firewall, and Collector listen address. Explain why `localhost` inside a Pod is not your host.
2. Install a selected Tailscale Kubernetes Operator version using the official documentation. Create a minimally scoped operator credential according to current guidance; store the secret securely in Kubernetes and never commit a manifest containing it. Record the namespace, ServiceAccount, operator permissions, and tag owner. Review RBAC/CRDs before installation; the operator requires permission to manage some Kubernetes resources, which is broader than a typical workload and must be documented.
3. Configure an egress Service to **one specific host and Collector port** following the [Tailscale guide](https://tailscale.com/docs/kubernetes-operator/egress/access-tailnet-service). Apply tailnet grants/ACLs from the proxy's identity/tag to host:port; do not grant every device access to every port. Add Kubernetes NetworkPolicy to restrict which namespaces/workloads can call the Service/proxy. Verify DNS, proxy labels, and CNI support before enabling deny rules.
4. Use the local Collector and backend prepared in Lab 09A. Configure a test receiver without sensitive data; verify gRPC/HTTP, TLS/certificate, and matching identities at both ends. Do not expose Grafana or OTLP publicly. Use a trusted debug Pod in an authorized namespace to send sample OTLP; confirm the Collector receives it and the backend stores the trace.
5. Run negative tests: a tailnet device without permission cannot reach host:port; a Kubernetes workload outside the policy cannot connect to the egress Service; and an invalid certificate is rejected if TLS is enabled. Distinguish tailnet-policy, network-policy, DNS, firewall, and TLS failures. Test only lab resources and delete the debug Pod.
6. Switch the frontend to the egress Service for Lab 10, make a request, and find its trace. Then briefly stop the host/tunnel, observe retries/drops, and restore it. Record the telemetry loss limits when the host is offline. Production traffic does not need to pass through this lab.

## Verification and troubleshooting

- Use `kubectl get pods,svc -n <namespace>` to inspect the operator/proxy; review endpoints, NetworkPolicy, and logs after redacting secrets.
- On the host, inspect Tailscale status, bind address/firewall, and Collector logs; do not print tokens. Identify the actual source IP because the egress proxy may change the source network address.
- Evidence: tag/identity policy and port, destination Service, TLS, one allowed connection, blocked connections, trace ID, and time window. If permissions are missing or the private path cannot be established, mark NOT CHECKED; do not substitute a public endpoint.
- The egress proxy restricts tailnet access by proxy identity, but multiple Pods may share the proxy unless Kubernetes networking restricts them. Verify both layers. Tailscale ACLs do not replace Kubernetes NetworkPolicy.

## Stop and recover

Stop the debug workload, Collector, and tunnel when finished; AKS may continue to incur costs. Next session, verify host/tailnet, policies, proxy, certificate, and Collector before creating a trace. At the end of the lab, remove the Service/proxy/operator as documented, revoke OAuth credentials/tags dedicated to the lab, and inspect remaining tailnet devices. Do not remove shared configuration or devices.

References: [Operator setup](https://tailscale.com/docs/kubernetes-operator/install-operator), [egress access](https://tailscale.com/docs/kubernetes-operator/egress/access-tailnet-service), [Tailscale pricing](https://tailscale.com/pricing), [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/).

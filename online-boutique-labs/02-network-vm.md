# Lab 02 — VNet, Linux VM, and cloud-init

**Time:** 90–120 minutes. **Prerequisite:** Lab 01. **Cost:** VMs, disks, public IPs, and load balancers may incur charges.

## Scenario

Prepare a network and an Nginx server to understand traffic flow before using AKS.

## Requirements

1. Create VNet `vnet-ob-lab` with address range `10.42.0.0/16` and two non-overlapping subnets: `snet-edge` (`10.42.1.0/24`) and `snet-app` (`10.42.2.0/24`). Describe the default route and when a custom route table is needed; do not create a route that breaks connectivity.
2. Create an NSG for the subnet/VM: allow HTTP 80 as designed and SSH 22 only from your public IP in `/32` form. Do not expose SSH to the Internet. Check default rules and rules at both subnet and NIC scope. If your dynamic IP changes, update the rule.
3. Create a small Linux VM with an SSH public key in `snet-app`. Assign a temporary public IP to the VM for this exercise; this is a basic networking lab, not a production private subnet. Use cloud-init to install Nginx and serve a page that says `Online Boutique lab`.
4. Test SSH with the key, HTTP, and cloud-init status. Explain why a subnet is not inherently public or private and how traffic travels from your machine to the VM.
5. Optional extension: route HTTP through Azure Load Balancer with a backend, health probe, and rule, then restrict VM access appropriately. Check pricing before creation. Application Gateway is a separate extension because of its cost and complexity.

## Hints

Portal → Virtual networks → Create; Network security groups → Security rules; Virtual machines → Create → Advanced → Custom data/cloud-init. The public key `~/.ssh/id_ed25519.pub` is not the private key; do not share the private key. `cloud-init status --long`, `systemctl status nginx`, and `curl` help distinguish initialization from network failures. After testing, use Portal → VM → Stop to deallocate; verify the state instead of only shutting down inside the guest.

## Verification

Use CLI/API to inspect VNet/subnets, effective routes/NSGs when permitted, NIC, public IP, and VM configuration. Test SSH if you configured an appropriate access path; test HTTP externally when allowed. Cloud-init results must be checked on the VM; the VM's existence does not prove Nginx is running. The optional load balancer requires separate checks for its probe, backend, and rule.

## Questions and cleanup

- Is an NSG allowing SSH from your IP sufficient if another NSG layer blocks it?
- How do Stop and Deallocate differ for compute billing?

After verification, delete the VM and resources dedicated to this lab. Check for remaining disks, NICs, and public IPs, and confirm their scope before deletion. Do not delete a VNet still used by another lab.

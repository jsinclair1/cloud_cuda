# Phase 1 — Networking follow-up

## Completed
- [x] Custom VPC and subnet
- [x] Firewall configuration
- [x] Private CPU VM provisioning
- [x] SSH through IAP
- [x] Linux routing table inspection
- [x] Cloud NAT and outbound HTTPS validation

## Optional learning objectives
- [ ] DNS resolution (`resolvectl status`)
- [ ] Explore non-sensitive GCP instance metadata
- [ ] Inspect CPU, memory and storage (`lscpu`, `free -h`, `lsblk`)
- [ ] Inspect listening sockets (`ss -tuln`)
- [ ] Review IAM roles and IAP permissions
- [ ] Review billing and resource cleanup

## Infrastructure automation
- [ ] Reproduce infrastructure using Terraform
- [ ] Explore Terraform state, planning and resource lifecycle

## Next phase — GPU infrastructure
- [ ] Provision an NVIDIA GPU instance
- [ ] Configure NVIDIA drivers and CUDA tooling
- [ ] Execute and benchmark a basic CUDA kernel using Rust

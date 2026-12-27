# linux-vds-hardening-guide
Step-by-step Ubuntu 26.04 LTS server hardening guide (SSH keys, SWAP, UFW, Fail2Ban, Docker)
# Linux VDS Hardening Guide (Ubuntu 26.04 LTS)

Practical documentation of securing a fresh KVM server for self-hosted AI automation (n8n, FastAPI, PostgreSQL) and Docker workloads.

## Server Spec
- Location: Germany (EU KVM VDS)
- OS: Ubuntu 26.04 LTS
- Resources: 1 vCPU, 2 GB RAM (+ 2 GB SWAP), 30 GB NVMe

## Completed Steps
- [ ] System update (`apt update && apt upgrade -y`)
- [ ] Configured 2 GB SWAP file (`/swapfile`)
- [ ] Created non-root sudo user (`devops`)
- [ ] Configured Ed25519 SSH key authentication
- [ ] Disabled root login and password auth in `/etc/ssh/sshd_config`
- [ ] Enabled UFW firewall (`22/tcp`, `80/tcp`, `443/tcp`)
- [ ] Installed Fail2Ban for SSH brute-force protection
- [ ] Installed Docker Engine & Docker Compose

## Useful Checks
```bash
df -h && free -h
ss -tulpn
sudo ufw status verbose

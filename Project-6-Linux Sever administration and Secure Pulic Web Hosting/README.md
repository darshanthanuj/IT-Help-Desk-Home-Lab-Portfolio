# Project 6 — Linux Server Administration & Secure Public Web Hosting

**Darshan Thanuj Hettiarachchi | Personal infrastructure lab | December 2026**

## Overview
I repurposed an unused Intel Core i5 laptop into an Ubuntu Server and deployed a publicly accessible professional portfolio using Nginx and Cloudflare Tunnel. The objective was to practise Linux administration, networking, secure remote access, deployment and systematic troubleshooting in a real home-lab environment.

**Live portfolio:** https://darshanthanuj.com

## Architecture
```mermaid
flowchart TD
    V[Internet visitors] -->|HTTPS| C[Cloudflare edge and DNS]
    T[cloudflared on Ubuntu] -->|Outbound encrypted tunnel| C
    T -->|HTTP loopback| N[Nginx]
    N --> F[Static portfolio files]
    W[Windows administration PC] -->|SSH and SCP over LAN| T
```
The tunnel is initiated outbound by the server. No inbound router port forwarding was configured. Public HTTPS terminates at Cloudflare; the local origin uses HTTP on loopback. SSH is restricted to the local network.

## Technologies
Ubuntu Server, Netplan, DHCP, DNS, OpenSSH, Ed25519, UFW, systemd, unattended-upgrades, Nginx, Cloudflare Tunnel, HTML, CSS, SCP, curl and SHA-256.

## Implementation
1. Installed Ubuntu Server on a spare laptop and resolved Wi-Fi configuration issues using Netplan.
2. Reserved the server address through the router and verified connectivity after restart.
3. Established SSH access from Windows, generated an Ed25519 key and disabled password and root SSH login after testing key authentication.
4. Configured UFW to deny unsolicited incoming traffic, allowing SSH and HTTP from the local subnet only.
5. Enabled automatic security updates and configured lid-close behaviour for continuous operation.
6. Installed Nginx and deployed static website files using SCP.
7. Registered a custom domain and configured a named Cloudflare Tunnel pointing to the local Nginx service.
8. Backed up the original website and deployed a revised responsive portfolio.
9. Investigated public styling issues using HTTP headers, SHA-256 comparisons and cache busting.

## Troubleshooting highlights
| Issue | Investigation | Resolution |
| --- | --- | --- |
| Wi-Fi / DHCP failure | Checked interfaces and Netplan configuration | Corrected interface mapping and YAML; applied DHCP configuration |
| Temporary tunnel rate limit | Quick tunnel returned HTTP 429 | Configured a named tunnel and custom domain |
| Public website styling differed from LAN | Compared CSS hashes and HTTP headers; cache purge alone did not help | Versioned stylesheet URL; public layout then worked |

## Validation
- SSH key-based access and local website access tested.
- Public HTTPS website tested on desktop and mobile data.
- International access confirmed by a family member in Sri Lanka.
- Public and local CSS hashes matched during troubleshooting.

## Security and limitations
Credentials and private network identifiers are omitted. Configuration examples in the accompanying document are sanitised, not raw exports. This is a personal lab, not enterprise production experience. Availability depends on home power, internet and hardware; no uptime SLA, penetration test or disaster recovery test is claimed.

## Skills developed
Linux service management, network diagnostics, SSH hardening, firewall configuration, DNS and tunnelling, static website deployment, cache troubleshooting and technical documentation.

## Detailed documentation
[Project 6 technical walkthrough (PDF)](Project-6-Linux-Server.pdf)

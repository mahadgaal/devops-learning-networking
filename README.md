# Hosting a Website on AWS EC2 with NGINX, Cloudflare DNS and an Elastic IP

![AWS EC2](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04_LTS-E95420?logo=ubuntu&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-web_server-009639?logo=nginx&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-DNS_%2B_proxy-F38020?logo=cloudflare&logoColor=white)

I bought a domain, launched an Ubuntu server on AWS EC2, installed NGINX, pointed a Cloudflare DNS record at it, and fixed the server's public address with an Elastic IP, so the default NGINX page loads on my own domain. This write-up covers the build, the problems I hit and how I diagnosed them.

## What this demonstrates

- Launching and securing a Linux server on **AWS EC2** (key pairs, security groups, least-privilege SSH access)
- Installing and managing a service with **systemd** (NGINX)
- **DNS**: A records, propagation, and checking resolution with `nslookup`
- **Cloudflare**: registrar, DNS, proxy mode and SSL/TLS modes
- **Troubleshooting** network faults methodically: SSH timeouts, an IPv6 rule mismatch, Cloudflare 522 errors and a changing public IP

## Architecture

```mermaid
flowchart LR
    A["Browser"] -->|"HTTPS"| B["Cloudflare: DNS and proxy"]
    B -->|"HTTP on port 80"| C["Elastic IP"]
    C --> D["EC2 t3.micro: Ubuntu and NGINX"]
    E["Security group: SSH from my IP only, HTTP from anywhere"] -.-> D
```

| Component | Detail |
|-----------|--------|
| Domain | `mahadgaal.co.uk`, registered with Cloudflare Registrar |
| Hostname | `nginx.mahadgaal.co.uk` |
| DNS | A record `nginx` pointing at the Elastic IP, proxied through Cloudflare |
| Compute | EC2 `t3.micro`, Ubuntu Server 26.04 LTS, `us-east-1` |
| Web server | NGINX default site, enabled at boot with systemd |
| Public address | AWS Elastic IP, so the address survives stop/start |
| Firewall | Security group `launch-wizard-1`: SSH (22) from my IP only, HTTP (80) from anywhere |
| TLS | Cloudflare SSL/TLS mode **Flexible** (HTTPS between visitor and Cloudflare) |

## Walkthrough

### 1. Launch the EC2 instance

- **AMI:** Ubuntu Server 26.04 LTS (free tier eligible)
- **Instance type:** `t3.micro`
- **Key pair:** a new `.pem` key pair for SSH
- **Security group:** SSH from my IP only, plus HTTP from the internet

![Instance name and AMI](screenshots/01-launch-name-and-ami.png)



![EC2 launch settings (1 of 2)](https://github.com/user-attachments/assets/d59d4afc-abef-4063-a6a4-a0e56cdc4d79)

![EC2 launch settings (2 of 2)](https://github.com/user-attachments/assets/8d3b1662-a27a-4882-9309-b92c25ac8fb9)

The launch wizard warns about rules open to `0.0.0.0/0`. That is expected for HTTP, because the site has to be public, but SSH is limited to my own IP.

### 2. Install and start NGINX

I connected over SSH from PowerShell, then installed NGINX and enabled it at boot:

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx
```

`status` should show `active (running)`. Browsing to the instance's public IP returned the default "Welcome to nginx!" page, which confirmed the server and the port 80 rule worked before DNS was involved.

![NGINX default page](screenshots/08-nginx-welcome-page.png)

### 3. Create the DNS record in Cloudflare

I added an **A record** that points `nginx.mahadgaal.co.uk` at the server's public IPv4 address.

| Type | Name | Content | Proxy |
|------|------|---------|-------|
| A | `nginx` | Elastic IP (hidden) | Proxied |

![Cloudflare DNS A record](https://github.com/user-attachments/assets/a0f06b0b-5770-486c-8049-2eb1b521eb35)

### 4. Fix the public IP with an Elastic IP

An instance's auto-assigned public IP is released when it is stopped, and a different one is assigned on restart. After a restart the A record pointed at an address that was no longer mine, and Cloudflare returned error 522.

To fix it permanently I allocated an **Elastic IP**, associated it with the instance and updated the A record to use it. The address now stays the same through stop and start. The IP addresses are blurred in the screenshots.

![Elastic IP allocated](https://github.com/user-attachments/assets/e7c3c601-31c4-4d63-bb89-be36fff17292)

![Elastic IP associated with the instance](https://github.com/user-attachments/assets/957b9cd7-2e02-48fe-b3c3-536b89f19ae7)

### 5. Result: NGINX on my own domain

![NGINX served on nginx.mahadgaal.co.uk](screenshots/09-nginx-on-custom-domain.png)

Checks I ran:

```powershell
nslookup nginx.mahadgaal.co.uk 1.1.1.1      # with the proxy on, this returns Cloudflare IPs
curl.exe -I http://nginx.mahadgaal.co.uk     # expect HTTP 200 and a Server: nginx header
```

## Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| SSH: `Connection timed out` | I was connecting to the wrong IP, and my "My IP" security group rule held an **IPv6** address while my connection used **IPv4** | Used the instance's Public IPv4 and replaced the rule with an IPv4 one |
| Browser "Connect" button fails | EC2 Instance Connect comes from AWS's IP ranges, so a rule limited to my IP blocks it | Expected behaviour. I SSH from PowerShell instead |
| Cloudflare **522** on first load | With the proxy on, Cloudflare tried to reach the origin over HTTPS on port 443, but the server had no certificate and no 443 rule | Set SSL/TLS mode to **Flexible**, so Cloudflare connects over HTTP on port 80 |
| Cloudflare **522** after a restart | The instance's auto-assigned public IP changed, so the A record was stale | Allocated an **Elastic IP** and updated the record |

### How I diagnosed the SSH timeout

`Test-NetConnection <ip> -Port 22` returned `TcpTestSucceeded : False`. The failed ping was expected, because EC2 blocks ICMP by default. A **timeout** (packets dropped) rather than **Permission denied** (key rejected) pointed at the network path, not the key. That led me to check the IP I was using, then the security group source, where I found the IPv6 rule.

### How I diagnosed the Cloudflare 522

The error page showed Browser OK, Cloudflare OK, Host error, so DNS and the proxy were fine and the origin connection was failing. The page loaded directly on the server's IP, so NGINX was healthy. Comparing the SSL/TLS mode with what the origin supports (port 80 only) explained the first 522. `nslookup` and the EC2 console showed the stale IP behind the second.

<details>
<summary>Screenshots from the troubleshooting</summary>

![Cloudflare SSL/TLS Full mode option](screenshots/07-cloudflare-ssl-full-option.png)

</details>

## Security considerations

- **SSH is limited to my IP.** Only HTTP (80) is open to the internet, which keeps the SSH port out of bot scans and brute-force attempts.
- **Key-based login only.** The `.pem` key stays out of the repository (`*.pem` is in `.gitignore`).
- **No sensitive data in screenshots.** My home IP, the server's IP and account details are blurred.
- **Flexible mode is a trade-off.** Traffic is encrypted between the visitor and Cloudflare, but not between Cloudflare and the server. That is acceptable for a default NGINX page, and not for anything handling real data. See next steps.

## Cost and clean-up

AWS charges for public IPv4 addresses, including Elastic IPs, and an Elastic IP that is not attached to a running instance is still billed. A stopped instance also keeps paying for its storage. When I am finished I terminate the instance and release the Elastic IP.

## What I learnt

- **A records** map a hostname to an IPv4 address, and they must track the address that actually belongs to the server.
- **Security groups** are a stateful, allow-only firewall around the instance. Each service needs its own inbound rule.
- **Restricting the source** of the SSH rule removes the server from broad internet scans.
- **IPv4 and IPv6 rules are separate.** A rule for an IPv6 address will not match an IPv4 connection.
- **Auto-assigned public IPs are temporary.** An Elastic IP is the AWS way to get a static address.
- **A timeout and a refusal mean different things**, which narrows the search quickly: a timeout points at the network path, "permission denied" at credentials.
- **Cloudflare's proxy changes what DNS returns**, and its SSL/TLS mode decides how it connects to the origin.
- **Region matters.** Resources live in one region (`us-east-1` here), and the console only shows the region selected.

## Next steps

- Open port 443, install a Let's Encrypt certificate with Certbot, and move Cloudflare to **Full (strict)** so the whole path is encrypted and verified.
- Restrict port 80 to Cloudflare's published IP ranges, so the server can only be reached through the proxy.
- Rebuild the setup as code (Terraform), so it can be created and destroyed repeatably.

## Repository contents

| File | Purpose |
|------|---------|
| [`commands.md`](commands.md) | Every command used, grouped by task |
| [`notes.md`](notes.md) | Concepts and error codes, plus my lesson notes |
| [`screenshots/`](screenshots) | Evidence of the setup |
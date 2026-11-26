# Commands used

Grouped by task. Replace `<ELASTIC-IP>` with the server's public address.

## 1. Connect to the instance (Windows PowerShell)

Restrict the key file's permissions. SSH refuses keys that other users can read:

```powershell
icacls .\nginx-key.pem /inheritance:r
icacls .\nginx-key.pem /grant:r "$($env:USERNAME):(R)"
```

Connect (Ubuntu's default user is `ubuntu`):

```powershell
ssh -i .\nginx-key.pem ubuntu@<ELASTIC-IP>
```

## 2. Install and run NGINX (Ubuntu)

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx
```

## 3. Test and troubleshoot

Is port 22 reachable? `TcpTestSucceeded` is the line that matters, because ping is blocked on EC2 by default:

```powershell
Test-NetConnection <ELASTIC-IP> -Port 22
```

What does the domain resolve to? With the Cloudflare proxy on, this returns Cloudflare IPs, not the server's:

```powershell
nslookup nginx.mahadgaal.co.uk 1.1.1.1
```

Clear the local DNS cache:

```powershell
ipconfig /flushdns
```

Check the web server over HTTP:

```powershell
curl.exe -I http://nginx.mahadgaal.co.uk
```

Find my public IPv4 (for the SSH security group rule):

```powershell
curl.exe -4 ifconfig.me
```

## 4. Cloudflare DNS record

| Type | Name | Content | Proxy |
|------|------|---------|-------|
| A | `nginx` | Elastic IP | Proxied (SSL/TLS mode: Flexible) |

## 5. Security group rules

| Type | Port | Source |
|------|------|--------|
| SSH | 22 | My IPv4 address (`/32`) |
| HTTP | 80 | `0.0.0.0/0` |
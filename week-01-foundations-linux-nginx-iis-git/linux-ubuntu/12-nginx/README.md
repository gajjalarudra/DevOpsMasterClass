# 12. NGINX: Web Server, Reverse Proxy & HTTPS

## Learning Goals
- Install NGINX and manage it with `systemd`.
- Understand the difference between serving static files and reverse proxying an application.
- Configure a site, test changes safely, and enable HTTPS with Certbot.
- Troubleshoot common NGINX, DNS, firewall, and certificate issues.

## What Is NGINX?

NGINX (pronounced “engine-x”) is a web server that can serve static files, act as a reverse proxy, and terminate HTTPS connections.

With a reverse proxy, clients connect to NGINX while the application listens on a private local port:

```text
Browser --HTTP/HTTPS--> NGINX :80/:443 --HTTP--> App :3000
```

This keeps the application port off the public internet and gives one place to manage routing and TLS.

## 1. Install and Start NGINX

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable --now nginx

# Check service status and version
sudo systemctl status nginx
nginx -v

# Test the local HTTP response
curl -I http://localhost
```

If UFW is enabled, allow web traffic. Keep SSH allowed before enabling UFW on a remote server, or you may lock yourself out. In AWS, also allow inbound TCP ports 80 and 443 in the instance's Security Group.

```bash
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw status
```

`Nginx Full` allows HTTP (80) and HTTPS (443). Do not open the application's private port (for example, 3000) to the internet when using NGINX as its reverse proxy.

## 2. Understand the Configuration Layout

- `/etc/nginx/nginx.conf` — Main configuration; includes other configuration files.
- `/etc/nginx/sites-available/` — Site configuration files.
- `/etc/nginx/sites-enabled/` — Enabled sites, usually symbolic links to `sites-available`.
- `/var/www/html/` — Default static website directory on Ubuntu.
- `/var/log/nginx/access.log` — Incoming request log.
- `/var/log/nginx/error.log` — Configuration and request error log.

The basic configuration hierarchy is:

```text
http {
    server {
        listen 80;
        server_name example.com;
        location / {
            # How to handle matching requests
        }
    }
}
```

`server` blocks select a virtual host; `location` blocks select how paths within that host are handled.

## 3. Configure a Static Website

Create a simple web root and a sample page:

```bash
sudo mkdir -p /var/www/example.com/html
echo '<h1>It works!</h1>' | sudo tee /var/www/example.com/html/index.html
```

Create `/etc/nginx/sites-available/example.com` with this content. Replace `example.com` with a domain you control:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name example.com www.example.com;

    root /var/www/example.com/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Enable the site, check the configuration, and reload NGINX:

```bash
sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

If the default site conflicts with your domain, disable it with `sudo rm /etc/nginx/sites-enabled/default`, then test and reload again. Only remove the symlink; keep the original file in `sites-available`.

## 4. Configure a Reverse Proxy

First, make sure your application is running locally on port `3000`. Test it from the server:

```bash
curl -I http://127.0.0.1:3000
```

Create or update `/etc/nginx/sites-available/example.com`:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name example.com www.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Enable the site if it is not already enabled, then validate and reload:

```bash
sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

`proxy_pass` sends matching requests to the application. The forwarded headers let the application know the original host, client address, and protocol. If the application needs WebSockets, configure the appropriate `Upgrade` and `Connection` headers as well.

## 5. Enable HTTPS with Certbot

Before requesting a certificate:
1. Replace `example.com` and `www.example.com` with your real domain names.
2. Point DNS A/AAAA records to the server's public IP. Remove any incorrect AAAA record if the server is not reachable over IPv6.
3. Allow inbound TCP ports 80 and 443 in UFW (if enabled) and in any cloud firewall/Security Group.
4. Confirm the HTTP site works from outside the server.

On Ubuntu, install Certbot using its Snap package:

```bash
sudo apt update
sudo apt install -y snapd
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/local/bin/certbot
```

Request and install a certificate. Certbot's NGINX plugin updates the site configuration to serve HTTPS:

```bash
sudo certbot --nginx -d example.com -d www.example.com
```

Follow the prompts, including the email address and HTTP-to-HTTPS redirect choice. Verify HTTPS and automatic renewal:

```bash
curl -I https://example.com
sudo certbot renew --dry-run
```

Certbot arranges renewal automatically. The dry run verifies that renewal can succeed; it does not replace checking that the domain and ports remain reachable.

## 6. Safe Configuration Change Workflow

```bash
# Back up the site file before editing
sudo cp /etc/nginx/sites-available/example.com \
  /etc/nginx/sites-available/example.com.bak

# Edit the configuration
sudo vi /etc/nginx/sites-available/example.com

# Validate syntax before applying changes
sudo nginx -t

# Reload only after the test succeeds
sudo systemctl reload nginx
```

If `nginx -t` fails, read the reported file and line, fix the configuration, and run the test again. Do not reload until the test succeeds. A reload applies configuration without abruptly stopping active connections.

## 7. Troubleshooting

| Symptom | Checks |
| :--- | :--- |
| Browser cannot connect | Check DNS, server public IP, cloud firewall/Security Group, UFW, and `sudo systemctl status nginx`. |
| NGINX returns `502 Bad Gateway` | Check whether the app is running and listening on the address and port in `proxy_pass`; test with `curl http://127.0.0.1:3000`. |
| NGINX returns `404 Not Found` | Check the selected `server_name`, `root`, `index`, and requested path. |
| NGINX fails to start or reload | Run `sudo nginx -t`, then read the reported file and line. |
| HTTPS certificate request fails | Check DNS A/AAAA records, public reachability on port 80, and that the requested names match `server_name`. |

```bash
# Check service status
sudo systemctl status nginx

# Validate all loaded configuration
sudo nginx -t

# Read recent NGINX errors
sudo tail -n 50 /var/log/nginx/error.log

# Follow errors while testing
sudo tail -f /var/log/nginx/error.log

# See which process is listening on web ports
sudo ss -tulnp | grep -E ':80|:443'
```

## Key Takeaways
- NGINX serves static files directly or forwards requests to an application as a reverse proxy.
- Site files go in `sites-available`; enable them through `sites-enabled`.
- Always run `sudo nginx -t` before reloading configuration.
- Keep backend application ports private; expose only the required web ports.
- Certbot can configure HTTPS and automate certificate renewal when DNS and network access are correct.

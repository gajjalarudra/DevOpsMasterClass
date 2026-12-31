# 11. Linux Networking & Firewall (`ufw`)

## Networking Layers DevOps Engineers Debug
- **IP & Routing:** Does the server have an IP and default gateway?
- **DNS:** Does the domain resolve to the expected IP?
- **Ports & Firewall:** Is the service listening (`0.0.0.0` vs `127.0.0.1`) and allowed by `ufw` / AWS Security Group?
- **HTTP/TLS:** Does the endpoint return `200 OK` with a valid certificate?

## Basic Connectivity Troubleshooting

```bash
# 1. Confirm local addresses and routes
ip a
ip r

# 2. Confirm DNS resolution
dig example.com +short

# 3. Confirm the service is listening
ss -tulnp | grep 8080

# 4. Test locally
curl -I http://127.0.0.1:8080

# 5. Test remotely
nc -zv server.example.com 8080
```

For a remote connection failure, check in this order:
1. DNS returns the correct address.
2. The application listens on the expected address and port.
3. UFW allows the port.
4. AWS Security Groups and Network ACLs allow the traffic.
5. Routing and intermediate firewalls allow the connection.

## Basic to Advanced Commands

| Command | Explanation | Where & How It's Used |
| :--- | :--- | :--- |
| `ip a` | Shows network interfaces and IP addresses | Confirm private IP on EC2 or Docker bridge (`docker0`) |
| `ip r` | Displays the kernel routing table | Debug VPC / NAT / default gateway issues |
| `ss -tulnp` | Lists all listening TCP/UDP ports + PIDs | Modern replacement for `netstat`; verify app bound port |
| `ping -c 4 8.8.8.8` | Tests basic ICMP reachability | Check internet/NAT connectivity |
| `traceroute google.com` | Shows every network hop to a destination | Spot where packets are being dropped |
| `dig example.com +short` | Performs fast DNS lookup | Verify Route 53 records and DNS propagation |
| `nslookup example.com` | Simple cross-platform DNS lookup | Quick DNS check on both Linux & Windows |
| `curl -Iv https://example.com` | Prints HTTP response headers & TLS details | Debug 404/502/504 errors and SSL certs |
| `curl -X POST -H "Content-Type: application/json" -d '{"ok":true}' http://localhost:8080/api` | Sends custom API requests from terminal | Test backend microservices directly |
| `nc -zv <host> 5432` | Tests if a remote TCP port is open | Check RDS / Redis connectivity inside a VPC |
| `sudo ufw status verbose` | Displays Ubuntu firewall rules and policies | Verify ports 22, 80, 443 are open |
| `sudo ufw allow 8080/tcp` | Opens TCP port 8080 through UFW | Expose app ports during testing |
| `sudo tcpdump -i eth0 port 80 -n` | Captures live network packets | Deep troubleshooting when requests vanish |
| `scp -i key.pem file.txt ubuntu@<ip>:/tmp/` | Securely copies files over SSH | Transfer configs or artifacts quickly |
| `rsync -avz src/ ubuntu@<ip>:/opt/app/` | Fast incremental file sync over SSH | Efficient folder backups and deployments |
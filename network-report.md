# Network Analysis Report – Task 3

## Environment
- OS: Linux (WSL)
- Tool Used: Linux Terminal

---

## IP Address Check
Command used:
```bash
ip a
```

Observation:
This command displayed the network interfaces and the IP address assigned to my system.

---

## Connectivity Test
Command used:
```bash
ping google.com
```

Observation:
The system successfully sent and received packets, confirming that internet connectivity was active.

---

## Open Ports & Services
Command used:
```bash
ss -tuln
```

Observation:
This command showed a list of active ports and listening services.

---

## DNS Resolution
Command used:
```bash
nslookup google.com
```

Observation:
The domain name was successfully converted into its IP address.

---

## Traceroute
Command used:
```bash
traceroute google.com
```

Observation:
This command showed the network path taken by data packets from my system to Google servers.

---

## Network Failure Simulation
Command used:
```bash
sudo nmcli networking off
sudo nmcli networking on
```

Observation:
In WSL, these commands do not fully disable networking due to environment limitations. This is expected behavior.

---

## Conclusion
This analysis helped me understand how networking works at a basic level and how to diagnose connectivity issues using Linux networking tools.

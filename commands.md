# Task 3 – Networking Basics for DevOps (Command Log)

This file contains all the networking-related commands I practiced as part of Task 3.

---

## 1. Checking IP Address

```bash
ip a
```

or

```bash
ifconfig
```

---

## 2. Testing Internet Connectivity

```bash
ping google.com
```

(Stop with Ctrl + C)

---

## 3. Checking Open Ports and Services

```bash
ss -tuln
```

or

```bash
netstat -tuln
```

---

## 4. DNS Resolution

```bash
nslookup google.com
```

or

```bash
dig google.com
```

---

## 5. Tracing Network Path

```bash
traceroute google.com
```

If not installed:

```bash
sudo apt install traceroute
```

---

## 6. Simulating Network Failure (WSL Observation)

```bash
sudo nmcli networking off
sudo nmcli networking on
```

Note: In WSL environment, these commands do not fully disable networking due to system limitations.

---

## Notes

All the above commands were executed in a Linux (WSL) environment. Screenshots of important outputs are included in the screenshots folder.

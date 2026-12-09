# 🔍 Nmap Cheatsheet

A personal quick-reference for [Nmap](https://nmap.org/) — the network mapper, with short explanations for each command.

> ⚠️ **Only scan networks and hosts you own or have explicit permission to test.* Unauthorised scanning can be illegal and will often get you blocked or reported.
> For safe practice, Nmap provides a public test host: `scanme.nmap.org`

---

## 📑 Table of Contents

- [Basics](#-basics)
- [Target Specification](#-target-specification)
- [Host Discovery](#-host-discovery)
- [Scan Techniques](#-scan-techniques)
- [Port Selection](#-port-selection)
- [Service & OS Detection](#-service--os-detection)
- [Timing & Performance](#-timing--performance)
- [NSE Scripts](#-nse-scripts)
- [Output Options](#-output-options)
- [Firewall / IDS Evasion](#-firewall--ids-evasion)
- [Handy Combos](#-handy-combos)
- [Understanding Port States](#-understanding-port-states)
- [Tips](#-tips)

---

## 🟢 Basics

```bash
# Install
sudo apt install nmap        # Debian/Ubuntu/Kali
brew install nmap            # macOS
# Windows: download installer from https://nmap.org/download.html

nmap --version               # Check installed version
nmap -V                      # Check installed version
nmap -h                      # Help / list of options
man nmap                     # Full manual

nmap -v 45.33.32.156         # Verbosity of the output
nmap -vv 45.33.32.156        # Increase the verbosity of the output even more
```

```bash
nmap 192.168.1.1             # Basic scan: top 1000 TCP ports on one host
nmap scanme.nmap.org         # Scan by hostname
```

> 💡 Many scan types (SYN scan, OS detection, UDP) need **root/admin**. Use `sudo` on Linux/macOS. Without root, Nmap falls back to a slower TCP connect scan (`-sT`).

---

## 🎯 Target Specification

| Command | What it does |
|---|---|
| `nmap 192.168.1.10` | Single IP |
| `nmap 192.168.1.10 192.168.1.20` | Multiple IPs |
| `nmap 192.168.1.1-50` | A range of IPs |
| `nmap 192.168.1.0/24` | A whole subnet (CIDR notation – 256 addresses) |
| `nmap -iL targets.txt` | Read targets from a file (one per line) |
| `nmap 192.168.1.0/24 --exclude 192.168.1.1` | Scan a subnet but skip a host |
| `nmap --excludefile skip.txt 10.0.0.0/24` | Skip hosts listed in a file |
| `nmap -iR 10` | Scan 10 random hosts (⚠️ don't do this – you don't own them) |

---
### IPv6 Scan (-6)

Enables IPv6 scanning in Nmap.

**Example:**
```bash
nmap -6 2001:db8::1
```

## 📡 Host Discovery

*"Which machines are actually online?"*

| Command | What it does |
|---|---|
| `nmap -sn 192.168.1.0/24` | **Ping sweep** – find live hosts, no port scan. Great first step on your home network. |
| `nmap -Pn 192.168.1.10` | **Skip host discovery** – treat host as online. Use when a firewall blocks ping and Nmap says "host seems down". |
| `nmap -sL 192.168.1.0/24` | **List scan** – just lists targets (and reverse-DNS names), sends nothing to them |
| `nmap -PS22,80,443 192.168.1.0/24` | TCP SYN ping on specific ports |
| `nmap -PA80 192.168.1.0/24` | TCP ACK ping |
| `nmap -PU53 192.168.1.0/24` | UDP ping |
| `nmap -PR 192.168.1.0/24` | ARP ping – very reliable on your local LAN (default on local networks anyway) |
| `nmap -n 192.168.1.0/24` | Don't do DNS resolution (faster) |

---

## 🛠 Scan Techniques

| Command | Name | Notes |
|---|---|---|
| `sudo nmap -sS target` | **TCP SYN ("stealth") scan** | Default when root. Fast, doesn't complete the TCP handshake. |
| `nmap -sT target` | **TCP connect scan** | Default without root. Completes the handshake, more likely to be logged. |
| `sudo nmap -sU target` | **UDP scan** | Finds DNS (53), SNMP (161), DHCP (67) etc. **Slow** – combine with `--top-ports`. |
| `sudo nmap -sA target` | **ACK scan** | Maps firewall rules (filtered vs unfiltered), not open ports. |
| `sudo nmap -sN / -sF / -sX target` | **Null / FIN / Xmas scans** | Odd flag combos that can slip past some simple firewalls. Unreliable on Windows. |
| `sudo nmap -sS -sU target` | TCP + UDP together | |

---

## 🔢 Port Selection

| Command | What it does |
|---|---|
| `nmap -p 22 target` | Single port |
| `nmap -p 22,80,443 target` | List of ports |
| `nmap -p 1-1000 target` | Port range |
| `nmap -p- target` | **All 65,535 ports** (slower, but finds services on unusual ports) |
| `nmap -p U:53,T:80 target` | Specific UDP and TCP ports (needs `-sU` too) |
| `nmap -p http,ssh target` | Ports by service name |
| `nmap -F target` | **Fast** – only the top 100 ports |
| `nmap --top-ports 20 target` | The 20 most common ports |
| `nmap --open target` | Only show open ports in the output (cleaner) |
| `nmap -r -p 20-25 192.168.40.20` | Sequential Port Scanning (-r) |

*Please note: 'U' and 'T' in here both stand for UDP and TCP, respectively. We're basically saying use UDP port 53 or TCP port 80 in this example.*
---
Show Scan Reasons (--reason)

Display the reason Nmap assigned to each port state.

Example:
  nmap --reason 192.168.40.20

Example output:

  22/tcp   open   ssh   syn-ack
  80/tcp   closed   http   reset

Common reasons:
- syn-ack - Target responded with SYN-ACK; port is open.
- reset - Target responded with TCP RST; port is closed.
- no-response - No response received.

Useful for: Understanding why Nmap classified a port as open, closed or filtered.

---
**Sequential Port Scanning**
  Disables Nmap's default port randomisation and scans ports in numerical order.
**Example**
```bash
nmap -r -p 20-25 192.168.40.20
```
**Scanning Order:**
20 -> 21 -> 22 -> 23 -> 24 -> 25
**When to use it:**
- When observing scan activity in Wireshark or tcpdump
- When wanting a predictable scanning order.
- Useful for learning and troubleshooting.

**NOTE:** It does not generally improve scan speed or accuracy.
---
## 🧠 Service & OS Detection

*"What's actually running on those ports?"*

| Command | What it does |
|---|---|
| `nmap -sV target` | **Version detection** – identifies the service and version (e.g. `OpenSSH 8.9p1`) |
| `nmap -sV --version-intensity 9 target` | More aggressive version probing (0–9, default 7) |
| `nmap -sV --version-light target` | Quicker, less thorough (intensity 2) |
| `sudo nmap -O target` | **OS detection** – guesses the operating system |
| `sudo nmap -O --osscan-guess target` | Guess more aggressively if unsure |
| `sudo nmap -A target` | **Aggressive** – OS detection + version detection + default scripts + traceroute. Very useful, but noisy. |

---

## ⏱ Timing & Performance

Timing templates go from `-T0` (slowest) to `-T5` (fastest).

| Template | Name | When to use |
|---|---|---|
| `-T0` | Paranoid | IDS evasion, extremely slow |
| `-T1` | Sneaky | IDS evasion, very slow |
| `-T2` | Polite | Uses less bandwidth, won't hammer the target |
| `-T3` | Normal | **Default** |
| `-T4` | Aggressive | ✅ Good choice for fast, reliable networks (your LAN, labs, CTFs) |
| `-T5` | Insane | Very fast, may miss results / be inaccurate |

```bash
nmap -T4 target                      # Common speedy choice
nmap --min-rate 1000 target          # Send at least 1000 packets/sec
nmap --max-retries 1 target          # Fewer retransmissions (faster, less accurate)
nmap --host-timeout 5m target        # Give up on a host after 5 minutes
```

> 💡 Press **Enter** (or `v`) during a running scan to see progress / increase verbosity.

---

## 📜 NSE Scripts

The **Nmap Scripting Engine** adds hundreds of extra checks. Scripts live in `/usr/share/nmap/scripts/`.

| Command | What it does |
|---|---|
| `nmap -sC target` | Run **default** safe scripts (same as `--script=default`) |
| `nmap --script=http-title target` | Run one specific script |
| `nmap --script=http-* target` | Run all scripts matching a pattern |
| `nmap --script=vuln target` | Run scripts in the **vuln** category (checks for known vulnerabilities) |
| `nmap --script=safe target` | Only scripts considered non-intrusive |
| `nmap --script="default and safe" target` | Combine categories |
| `nmap --script-help=ssl-enum-ciphers` | Show what a script does |
| `nmap --script-updatedb` | Refresh the script database |

**Useful scripts to know:**

```bash
nmap -p 80,443 --script=http-title target          # Grab web page titles
nmap -p 80,443 --script=http-headers target        # Show HTTP headers
nmap -p 443 --script=ssl-enum-ciphers target       # List TLS versions & ciphers
nmap -p 443 --script=ssl-cert target               # Show the SSL certificate
nmap -p 22 --script=ssh2-enum-algos target         # SSH algorithms supported
nmap -p 445 --script=smb-os-discovery target       # Windows/SMB info
nmap -p 53 --script=dns-brute target.com           # Brute-force subdomains
nmap --script=banner target                        # Grab service banners
nmap -sU -p 161 --script=snmp-info target          # SNMP info
```

**Script categories:** `auth`, `broadcast`, `brute`, `default`, `discovery`, `dos`, `exploit`, `external`, `fuzzer`, `intrusive`, `malware`, `safe`, `version`, `vuln`

> ⚠️ `brute`, `dos`, `exploit` and `intrusive` scripts can disrupt services — only use them in labs or with permission.

---

## 💾 Output Options

| Command | What it does |
|---|---|
| `nmap -oN scan.txt target` | **Normal** output (human-readable) to file |
| `nmap -oX scan.xml target` | **XML** output (for tools / importing) |
| `nmap -oG scan.gnmap target` | **Grepable** output (easy to `grep`/`awk`) |
| `nmap -oA myscan target` | **All three** formats at once (`myscan.nmap`, `.xml`, `.gnmap`) ✅ recommended |
| `nmap -v target` / `-vv` | More verbose output (shows results as they're found) |
| `nmap -d target` | Debug output |
| `nmap --reason target` | Show *why* a port is in its state |
| `nmap --packet-trace target` | Show every packet sent/received (learning tool) |
| `nmap --resume myscan.gnmap` | Resume an interrupted scan |

```bash
# Turn XML into a nice HTML report
xsltproc scan.xml -o scan.html

# Pull live hosts out of grepable output
grep "Up" scan.gnmap | cut -d " " -f 2
```

---

## 🥷 Firewall / IDS Evasion

*For authorised testing / learning how defences react.*

| Command | What it does |
|---|---|
| `sudo nmap -f target` | Fragment packets |
| `sudo nmap --mtu 24 target` | Custom fragment size (multiple of 8) |
| `sudo nmap -D RND:5 target` | Mix your scan in with 5 random decoy IPs |
| `sudo nmap -g 53 target` | Use source port 53 (some firewalls trust DNS) |
| `nmap --data-length 25 target` | Append random data to packets |
| `nmap --spoof-mac 0 target` | Random MAC address (local network only) |
| `nmap --scan-delay 1s target` | Wait between probes |

---

## ⚡ Handy Combos

```bash
# 1. Who's on my home network?
sudo nmap -sn 192.168.1.0/24

# 2. Quick look at a host
nmap -F -T4 192.168.1.10

# 3. Solid "standard" scan – versions + default scripts, save everything
sudo nmap -sC -sV -T4 -oA standard 192.168.1.10

# 4. Full TCP port scan, then deep-dive the open ones
sudo nmap -p- --min-rate 1000 -T4 -oA allports 192.168.1.10
sudo nmap -p 22,80,8080 -sC -sV -oA detailed 192.168.1.10

# 5. Everything (noisy!)
sudo nmap -A -p- -T4 -oA full 192.168.1.10

# 6. Top UDP ports
sudo nmap -sU --top-ports 50 -T4 192.168.1.10

# 7. Check a host for known vulnerabilities
sudo nmap -sV --script=vuln 192.168.1.10

# 8. Find all web servers on a subnet
nmap -p 80,443,8080,8443 --open 192.168.1.0/24

# 9. Find all SSH servers on a subnet
nmap -p 22 --open -sV 192.168.1.0/24

# 10. Host blocks ping? Force the scan
nmap -Pn -sV 192.168.1.10

# 11. Check TLS/SSL configuration of a website
nmap -p 443 --script=ssl-enum-ciphers,ssl-cert example.com

# 12. Safe practice target
nmap -sV -T4 scanme.nmap.org
```

---

## 🚦 Understanding Port States

| State | Meaning |
|---|---|
| **open** | A service is listening and accepting connections |
| **closed** | Host is reachable, but nothing is listening on that port |
| **filtered** | A firewall/filter is dropping probes – Nmap can't tell if it's open |
| **unfiltered** | Port is reachable, but Nmap can't tell open vs closed (seen with `-sA`) |
| **open\|filtered** | Can't tell if open or filtered (common with UDP and `-sN/-sF/-sX`) |
| **closed\|filtered** | Can't tell if closed or filtered (rare, idle scan) |

---

## 💡 Tips

- **Start small, go bigger:** ping sweep (`-sn`) → quick scan (`-F`) → full scan (`-p-`) → detail on open ports (`-sC -sV`).
- **Always save output** with `-oA` — you'll want to look back at it.
- **`-sV` is the most useful flag** for figuring out what you're dealing with.
- **"Host seems down"?** Try `-Pn`.
- **UDP is slow** — limit it with `--top-ports`.
- **Use `--reason`** when a result doesn't make sense.
- **Combine flags freely:** `sudo nmap -sS -sV -O -p- -T4 --open -oA results target`
- **GUI option:** [Zenmap](https://nmap.org/zenmap/) is the official graphical front-end — handy for seeing the command a profile builds.

---

### Specify Network Interface (-e)

The `-e` option tells Nmap which network interface to use when performing a scan.

**Syntax:**
```bash
nmap -e <interface> <target>
```

**Example:**
```bash
nmap -e eth0 192.168.40.20
```

This tells Nmap to scan `192.168.40.20` using the `eth0` network interface.

**How to identify your network interfaces:**
```bash
ip -br addr
```

**Common interface names:**
- `eth0` – Ethernet interface (can be virtual in a VM).
- `eth1` – Another Ethernet interface.
- `wlan0` – Wireless interface.
- `tun0` – VPN tunnel interface.
- `lo` – Loopback interface.

**Combining with other options:**

Fast scan using a specific interface:
```bash
nmap -F -e eth0 192.168.40.20
```

Scan an entire subnet:
```bash
nmap -e eth0 192.168.40.0/24
```

Scan a subnet while excluding specified IP addresses:
```bash
nmap -F -e eth0 192.168.40.0/24 --excludefile ip.txt
```

**When to use it:**
- When your machine has multiple network interfaces.
- When you want to specify which network adapter Nmap should use.
- When working with virtual machines, VPNs or multiple networks.

**Important:**
- `-e` specifies the interface; it does not assign an IP address.
- The interface should be configured and have a suitable route to the target.
- Use `ip route get <target-IP>` to check which interface Linux would normally use to reach a target.

**Useful command:**
```bash
ip route get 192.168.40.20
```
---
## 📚 References

- Official reference guide: <https://nmap.org/book/man.html>
- NSE script list: <https://nmap.org/nsedoc/>
- Nmap Network Scanning (free online book): <https://nmap.org/book/>

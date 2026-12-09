# Linux IP Networking Commands

## 1. Introduction

The Linux `ip` command is used to configure and manage network interfaces, IP addresses, routing tables, and network-related settings.

**General syntax:**

```bash
ip [ OPTIONS ] OBJECT COMMAND
```

Common objects:

| Object | Description |
|---|---|
| `addr` | Manage IP addresses |
| `link` | Manage network interfaces |
| `route` | Manage routing tables |
| `neigh` | Manage ARP/neighbour tables |
| `rule` | Manage routing policy rules |
| `netns` | Manage network namespaces |
| `tunnel` | Manage network tunnels |
| `maddr` | Manage multicast addresses |
| `monitor` | Monitor network changes |

## Commonly Used Commands
| Command | What it tells you |
| --- | --- |
| ip addr show | All interface IP Configuration | 
| ip -br addr | Brief interface/IP overview | 
| ip -br -4 addr | Brief IPv4 overview | 
| ip link show | Interface and MAC information |
| ip route | Routing table and default gateway | 
| ip route get IP | Interface used to reach a destination | 
| hostname -I | Assigned IP addresses | 
| ip neigh show | Discovered neighbours and MAC addresses | 
| sudo arp-scan --localnet | Discover devices on the local network |

## 2. IP Address Management

### Display IP addresses

```bash
ip addr show
ip addr
ip a
```

### Display IPv4 addresses only

```bash
ip -4 addr show
```

### Display IPv6 addresses only

```bash
ip -6 addr show
```

### Display addresses on a specific interface

```bash
ip addr show dev eth0
```

### Assign an IP address

```bash
sudo ip addr add 192.168.50.10/24 dev eth0
```

### Remove an IP address

```bash
sudo ip addr del 192.168.50.10/24 dev eth0
```

### Remove all IP addresses from an interface

```bash
sudo ip addr flush dev eth0
```

## 3. Network Interface Management

### Display network interfaces

```bash
ip link show
ip link
ip l
```

### Enable an interface

```bash
sudo ip link set eth0 up
```

### Disable an interface

```bash
sudo ip link set eth0 down
```

### Change MTU

```bash
sudo ip link set eth0 mtu 1500
```
*MTU, stands for Maximum Transmission Unit, is the maximum size of a packet (more precisely, the network-layer packet) that a network interface can transmit in a single frame without fragmentation.*

### Rename an interface

```bash
sudo ip link set eth0 name ens33
```

### Enable promiscuous mode

```bash
sudo ip link set eth0 promisc on
```
*Promiscuous mode allows a network interface to receive all network packets it can on the network segment, even if those packets aren't specifically addressed to that interface's MAC address.*

### Disable promiscuous mode

```bash
sudo ip link set eth0 promisc off
```

## 4. Routing Management

### Display routing table

```bash
ip route show
ip route
ip r
```

### Display the route to a destination

```bash
ip route get 8.8.8.8
```

### Add a route

```bash
sudo ip route add 192.168.60.0/24 via 192.168.50.1
```

### Delete a route

```bash
sudo ip route del 192.168.60.0/24
```

### Add a default gateway

```bash
sudo ip route add default via 192.168.50.1
```

### Delete a default gateway

```bash
sudo ip route del default
```

## 5. Neighbour / ARP Management

### Display neighbour table

```bash
ip neigh show
```

### Display neighbours on a specific interface

```bash
ip neigh show dev eth0
```

### Look up a specific neighbour

```bash
ip neigh get 192.168.50.1 dev eth0
```

### Flush neighbour entries

```bash
sudo ip neigh flush dev eth0
```

## 6. Additional Linux Networking Commands

| Command | Description |
|---|---|
| `hostname -I` | Display assigned IP addresses |
| `ping 8.8.8.8` | Test network connectivity |
| `ping -c 4 8.8.8.8` | Send four ping requests |
| `ss -tulnp` | Display listening TCP/UDP sockets |
| `ss -ant` | Display TCP connections |
| `traceroute 8.8.8.8` | Trace network path |
| `nslookup google.com` | Perform DNS lookup |
| `dig google.com` | Query DNS records |
| `ethtool eth0` | Display interface information |
| `ip monitor` | Monitor network changes |
| `ip help` | Display command help |

## 7. Practical Example: Manually Configure a Network Interface

Assign a static IP address to `eth0`:

```bash
sudo ip addr add 192.168.50.10/24 dev eth0
```

Enable the interface:

```bash
sudo ip link set eth0 up
```

Verify the configuration:

```bash
ip addr show dev eth0
```

Check the routing table:

```bash
ip route show
```

Test connectivity:

```bash
ping -c 4 192.168.50.1
```

## 8. Important Notes

- `sudo` provides administrator privileges.
- `addr` manages IP addresses.
- `link` manages network interfaces.
- `route` manages routing tables.
- `neigh` manages neighbour/ARP information.
- `add` assigns or creates a configuration.
- `del` removes a configuration.
- `show` displays information.
- `set` changes interface settings.
- `up` enables an interface.
- `down` disables an interface.
- `/24` represents a subnet prefix length equivalent to `255.255.255.0`.

**Note:** IP address and route changes made using the `ip` command are generally temporary. They may not persist after a reboot or network service restart. Permanent configuration depends on the Linux distribution and its network manager.

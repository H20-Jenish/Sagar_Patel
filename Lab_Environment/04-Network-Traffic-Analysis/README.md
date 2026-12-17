# 🔵 LAB 04: Network Traffic Analysis

**Difficulty:** Beginner  
**Environment:** Kali Linux → Ubuntu Server  
**Category:** Network Security  

---

## 📖 Scenario

You are investigating network communication between two systems to understand normal traffic patterns and identify potentially suspicious activity.

---

## 🎯 Objectives

- Capture network packets
- Analyze network protocols
- Understand TCP communication
- Identify source and destination addresses
- Review DNS traffic
- Investigate network connections

---

## 🛠️ Tools

| Tool | Purpose |
|------|---------|
| Wireshark | Graphical packet analyzer |
| tcpdump | Command-line packet capture |
| Kali Linux | Attack/assessment platform |
| Ubuntu Server | Target system for traffic generation |

---

## 🔬 Lab Methodology & Step-by-Step Configuration

### Phase 1: Prepare the Capture Environment

#### Step 1.1: Install Wireshark on Kali Linux

```bash
apt update && apt install wireshark -y
```

**Image Placeholder:** `[IMAGE: Terminal output showing Wireshark installation]`

---

#### Step 1.2: Identify Network Interfaces

```bash
ip addr show
# or
ifconfig -a
```

Note the interface name (e.g., `eth0`, `wlan0`) and its IP address.

**Image Placeholder:** `[IMAGE: Terminal output showing network interfaces]`

---

### Phase 2: Start Wireshark Capture

#### Step 2.1: Launch Wireshark

Click on the Wireshark icon or run from terminal:
```bash
wireshark
```

**Image Placeholder:** `[IMAGE: Wireshark main window opened]`

---

#### Step 2.2: Select Network Interface for Capture

In Wireshark, click **Stop All Captures** (if any running), then right-click on the interface list → **Select Interface** → Choose your target interface (e.g., `eth0`).

**Image Placeholder:** `[IMAGE: Screenshot of Wireshark interface selection dialog]`

---

#### Step 2.3: Start Packet Capture

Click the green **Start** button in Wireshark toolbar. The capture bar will appear at the bottom showing packets being captured.

**Image Placeholder:** `[IMAGE: Screenshot of Wireshark with capture started (green bar)]`

---

### Phase 3: Generate Network Traffic on Target System

#### Step 3.1: Open Terminal on Ubuntu Server

```bash
sudo -s
# or just open a terminal and run commands as root
```

**Image Placeholder:** `[IMAGE: Terminal opened on Ubuntu Server]`

---

#### Step 3.2: Generate DNS Requests

Use `nslookup` or `dig` to query DNS servers:

```bash
nslookup google.com
# or
dig google.com
```

This generates DNS queries that will appear in the capture.

**Image Placeholder:** `[IMAGE: Terminal showing nslookup output]`

---

#### Step 3.3: Establish SSH Connection

From another machine (or same machine), initiate an SSH connection to the Ubuntu server:

```bash
ssh user@192.168.x.x
```

This generates TCP SYN, ACK, and data packets for the SSH session.

**Image Placeholder:** `[IMAGE: Terminal showing successful SSH login]`

---

#### Step 3.4: Generate Additional Traffic

- **HTTP request**: `curl http://example.com`
- **Ping test**: `ping -c 4 192.168.x.x`
- **FTP connection**: Use `ftp` command

**Image Placeholder:** `[IMAGE: Terminal showing various network commands]`

---

### Phase 4: Analyze Captured Packets in Wireshark

#### Step 4.1: View Packet Details

Click on any packet and examine the **Details** pane to see protocol hierarchy (Ethernet → IP → TCP → Application).

**Image Placeholder:** `[IMAGE: Screenshot of Wireshark packet details pane]`

---

#### Step 4.2: Apply Wireshark Filters

Use the filter bar at the top to narrow down traffic:

| Filter | Purpose |
|--------|---------|
| `dns` | Show only DNS packets |
| `tcp` | Show all TCP traffic |
| `tcp.port == 22` | Show SSH traffic |
| `tcp.flags.syn == 1` | Show SYN packets (TCP handshake) |
| `ip.addr == 192.168.x.x` | Show traffic to/from specific IP |

**Image Placeholder:** `[IMAGE: Screenshot of Wireshark filter bar with filters applied]`

---

#### Step 4.3: Analyze DNS Traffic

Apply filter: `dns`

Examine each packet for:
- **Query**: What domain is being requested?
- **Response**: IP address returned
- **Transaction ID**: Unique identifier matching query/response pair
- **Flags**: QR (response), AA (authoritative) flags

**Image Placeholder:** `[IMAGE: Screenshot of DNS query and response packets]`

---

#### Step 4.4: Analyze TCP Handshake

Apply filter: `tcp.flags.syn == 1` or look for the three-way handshake sequence:
1. **SYN** - Client initiates connection (seq=0, ack=0)
2. **SYN-ACK** - Server responds (ack=SYN+1)
3. **ACK** - Client acknowledges (ack=SYN+1)

**Image Placeholder:** `[IMAGE: Screenshot of TCP three-way handshake]`

---

#### Step 4.5: Identify Source and Destination Addresses

From any packet, note:
- **Source IP**: Originating machine
- **Destination IP**: Target machine
- **Source Port**: Application port on sender
- **Destination Port**: Application port on receiver

**Image Placeholder:** `[IMAGE: Screenshot showing source/destination IPs in Wireshark]`

---

### Phase 5: Document Network Communication Patterns

#### Step 5.1: Create Traffic Summary Table

| Protocol | Source IP | Destination IP | Ports | Count |
|----------|-----------|----------------|-------|-------|
| DNS | Ubuntu Server | 8.8.8.8 | 53 | X |
| SSH | Client | Ubuntu Server | 22 | Y |
| HTTP | Browser | Web Server | 443 | Z |

**Image Placeholder:** `[IMAGE: Traffic summary table]`

---

#### Step 5.2: Identify Anomalies

Look for:
- Unusual port numbers (e.g., 137, 138, 139 - NetBIOS)
- High packet rate from single source
- Packets with unusual flags (FIN without ACK, RST without prior connection)
- DNS queries to suspicious domains

**Image Placeholder:** `[IMAGE: Screenshot highlighting anomalous traffic]`

---

## 📸 GitHub Evidence Checklist

| Item | Description | Status |
|------|-------------|--------|
| Wireshark packet captures | Raw capture file or screenshots | ☐ |
| DNS query analysis | Filtered and examined packets | ☐ |
| TCP handshake screenshots | Three-way handshake evidence | ☐ |
| Protocol analysis | Detailed protocol breakdown | ☐ |
| Network traffic findings | Summary of observed patterns | ☐ |

---

## 🧠 Skills Demonstrated

- Packet Analysis
- Network Protocols
- TCP/IP
- DNS Analysis
- Network Traffic Investigation

---

## 🔍 Additional Wireshark Filters and Commands

```bash
# Save capture to file
sudo tcpdump -i eth0 -w capture.pcap

# Analyze saved capture with tcpdump
tcpdump -r capture.pcap -nn

# Filter by port in tcpdump
tcpdump -i eth0 port 22

# Count packets per protocol
tcpdump -i eth0 | awk '{print $3}' | sort | uniq -c
```

---

## ✅ Completion Checklist

- [ ] Installed Wireshark on Kali Linux
- [ ] Identified network interface for capture
- [ ] Started packet capture in Wireshark
- [ ] Generated DNS requests on Ubuntu Server
- [ ] Established SSH connection to generate TCP traffic
- [ ] Applied and used Wireshark filters (dns, tcp)
- [ ] Analyzed DNS query/response packets
- [ ] Documented TCP three-way handshake
- [ ] Identified source/destination addresses
- [ ] Created traffic summary table

---

## 📚 References

- [Wireshark Official Documentation](https://wiki.wireshark.org/)
- [TCP/IP Stack - Wireshark Book](https://www.wiresharkbook.com/)
- [MITRE ATT&CK - Network Traffic Analysis: T1598]

---

**Image Placeholder:** `[IMAGE: Complete lab report with all evidence screenshots and traffic analysis summary]`

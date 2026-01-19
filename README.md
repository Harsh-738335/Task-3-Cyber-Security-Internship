# Network Traffic Analysis Using Wireshark

## Objective
The objective of this task is to understand basic networking concepts by capturing and analyzing live network traffic. This includes identifying different protocols, observing TCP connections, analyzing DNS queries, and distinguishing between encrypted and plain-text traffic.

---

## Tools Used
- **Primary Tool:** Wireshark  
- **Alternative Tools:** tcpdump, Microsoft Network Monitor  

---

## Basic Networking Concepts

- **IP Address:** Identifies a device on a network  
- **MAC Address:** Physical address of a network interface  
- **DNS:** Resolves domain names into IP addresses  
- **TCP:** Reliable, connection-oriented protocol  
- **UDP:** Connectionless, faster protocol  

---
## Task Steps

### 1. Install Wireshark
Wireshark was installed and run with administrator privileges.  
The active network interface (Wi-Fi/Ethernet) was selected for capturing traffic.

---

### 2. Capture Live Network Traffic
Live packets were captured while performing normal activities such as:
- Browsing websites  
- Using internet services  

---

### 3. Apply Packet Filters
The following Wireshark display filters were used:
- HTTP traffic:
- DNS traffic:
- TCP traffic:

---
### 4. Observe TCP Three-Way Handshake
The TCP connection process was observed:
1. SYN – Client initiates connection  
2. SYN-ACK – Server responds  
3. ACK – Client acknowledges  

This confirms reliable TCP communication.

---

### 5. Identify Plain-Text and Encrypted Traffic
- **HTTP:** Data visible in readable plain text  
- **HTTPS:** Data encrypted and shown as TLS packets  
- Encrypted traffic protects sensitive information

---

### 6. DNS Query Analysis
DNS packets were analyzed to observe:
- Domain name requested  
- Source and destination IP addresses  
- DNS server responses with resolved IP addresses  

---

### 7. Save Packet Capture
Captured traffic was saved as a `.pcapng` file for later analysis:


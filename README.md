# Task 5: Capture and Analyze Network Traffic Using Wireshark

## 1. Objective
To capture live network packets and analyze network traffic using Wireshark. The task focuses on identifying different network protocols and understanding basic packet-level communication.

## 2. Tool Used
- Wireshark (Free Network Protocol Analyzer)

## 3. Work Performed
1. Installed Wireshark on Windows.
2. Started capturing live network traffic using the Wi-Fi network interface.
3. Generated network traffic by browsing websites.
4. Stopped and saved the packet capture.
5. Applied display filters to identify different network protocols.
6. Analyzed DNS, TCP, and TLS packets.
7. Viewed the Protocol Hierarchy to understand the protocols present in the captured traffic.

## 4. Protocols Identified

### 4.1 DNS (Domain Name System)
DNS translates domain names into IP addresses. DNS packets were identified using the `dns` display filter.

### 4.2 TCP (Transmission Control Protocol)
TCP provides reliable and ordered data transmission between devices over a network. TCP packets were identified using the `tcp` display filter.

### 4.3 TLS (Transport Layer Security)
TLS provides encryption and secure communication over networks. TLS packets were identified using the `tls` display filter.

## 5. Wireshark Display Filters

| Protocol | Display Filter |
|---|---|
| DNS | `dns` |
| TCP | `tcp` |
| TLS | `tls` |

These filters were used to display and analyze specific types of network packets.

## 6. Files Included

- `Task5_Network_Traffic.pcap` – Captured network traffic file.
- `Task5_Screenshots/` – Screenshots of the packet analysis.
  - `DNS.png` – DNS packet analysis.
  - `TCP.png` – TCP packet analysis.
  - `TLS.png` – TLS packet analysis.
  - `Protocol_Hierarchy.png` – Protocol hierarchy analysis.

## 7. Outcome
Successfully captured and analyzed live network traffic using Wireshark. Identified three different network protocols: DNS, TCP, and TLS. Gained practical knowledge of packet capture, display filtering, and network protocol analysis.

## 8. Conclusion
This task provided hands-on experience in network traffic monitoring and protocol analysis using Wireshark. It helped develop an understanding of network communication, different protocols, and basic network troubleshooting techniques.

## 9. Interview Questions and Answers

### Q1. What is Wireshark used for?
Wireshark is a network protocol analyzer used to capture, monitor, and analyze network traffic.

### Q2. What is a packet?
A packet is a small unit of data transmitted over a network. It contains information such as source address, destination address, and payload.

### Q3. How to filter packets in Wireshark?
Packets can be filtered using the display filter bar. For example:
- `dns` – Displays DNS packets.
- `tcp` – Displays TCP packets.
- `tls` – Displays TLS packets.

### Q4. What is the difference between TCP and UDP?
TCP is connection-oriented and provides reliable data delivery. UDP is connectionless and provides faster communication without guaranteeing delivery or packet order.

### Q5. What is a DNS query packet?
A DNS query packet is a request sent to a DNS server to find the IP address associated with a domain name.

### Q6. How can packet capture help in troubleshooting?
Packet capture helps identify network problems such as slow communication, packet loss, connection failures, and unusual network activity.

### Q7. What is a protocol?
A protocol is a set of rules that defines how devices communicate and exchange data over a network.

### Q8. Can Wireshark decrypt encrypted traffic?
Wireshark can decrypt certain encrypted traffic if the required session keys or secrets are available. Without them, encrypted application data generally cannot be read.

---

**Task Status:** Completed

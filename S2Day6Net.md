# **MODULE 7: Network Security & Analysis**

## **1. Fundamentals of Network Hacking**

- Network hacking: Finding and exploiting network weaknesses.
- White Hat: Ethical hacker.
- Black Hat: Malicious hacker.
- Grey Hat: Operates between ethical and unauthorized hacking.

## **2. Network Footprinting**

Collecting information about a network.

- Passive: Collecting public information.
- Active: Directly interacting with authorized systems.

**Tools:** Nmap, WHOIS, nslookup, traceroute.

## **3. Network Sniffing & Packet Captures**

- Sniffing: Capturing network traffic.
- PCAP: File containing captured packets.
- Wireshark: Analyzes network packets.
- tcpdump: Command-line packet analyzer.

**Wireshark filters:**

```
arp
dns
tcp
udp
icmp
http
```

## **4. Switch Attacks**

- MAC Flooding: Overwhelming a switch's MAC table.
- VLAN Hopping: Attempting unauthorized access between VLANs.
- STP Manipulation: Interfering with network switching.

**Prevention:** Port security, VLAN configuration, and monitoring.

## **5. ARP Poisoning & DNS Spoofing**

**ARP:** Maps IPv4 addresses to MAC addresses.

**ARP Poisoning:** Providing false ARP information.

**DNS:** Converts domain names into IP addresses.

**DNS Spoofing:** Providing false DNS information.

**Prevention:** Dynamic ARP Inspection, DNSSEC, and secure DNS resolvers.

## **6. DoS & DDoS**

- DoS: Attempts to make a service unavailable.
- DDoS: Uses multiple sources to disrupt a service.

**Effects:** Website downtime and network disruption.

**Prevention:** Firewalls, rate limiting, traffic filtering, and DDoS protection.

Attack 35 /sLegitimate 40 /s

Queue 0/80

Wait \~0 s

Capacity 120 /s

75 /s served

75 /s arrive within 120 /s capacity, so no backlog grows

Attack traffic

/s

Give feedback

## **7. General Prevention Techniques**

1. Use firewalls.
2. Use strong passwords.
3. Update network devices.
4. Monitor network traffic.
5. Use encryption.
6. Configure VLANs.
7. Use IDS/IPS.

## **8. Lab Class**

Important commands:

**Windows**

```
ipconfig
arp -a
tracert example.com
```

**Linux**

```
ip addr
ip neigh
traceroute example.com
```

**DNS**

```
nslookup example.com
```

**Wireshark filters**

```
arp
dns
tcp
udp
```

## **9. Important Exam Terms**

| Term | Meaning                       |
| ---- | ----------------------------- |
| IP   | Internet Protocol             |
| MAC  | Media Access Control          |
| ARP  | Address Resolution Protocol   |
| DNS  | Domain Name System            |
| DoS  | Denial of Service             |
| DDoS | Distributed Denial of Service |
| IDS  | Intrusion Detection System    |
| IPS  | Intrusion Prevention System   |
| PCAP | Packet Capture                |

**End of Module 7 notes.**

## How the Internet Works: Packets, Protocols, and Ports

The Internet is a massive network of interconnected devices that communicate using a common set of rules. To understand security, you must first understand how data moves from one machine to another. Every email, website, or video you access is broken into **small chunks of data called packets** and sent across networks until they reach their destination.

These packets follow a set of **protocols**, or agreed-upon rules, that ensure devices can understand each other regardless of who made them. The most common protocol suite used on the Internet is **TCP/IP**. When packets travel, they carry information about where they came from, where they’re going, and how to be reassembled once they arrive.

**Ports** act like doors or endpoints on a device that listen for specific types of network traffic. For example:
- **Port 80 (HTTP)** – Unencrypted web traffic  
- **Port 443 (HTTPS)** – Secure web traffic  
- **Port 25 (SMTP)** – Email transmission  
- **Port 22 (SSH)** – Secure remote login  

If a port is open, it can receive data. If it is closed or filtered, traffic is blocked — which is an important security measure.

### Real-World Example
In 2021, a major vulnerability was discovered in Microsoft Exchange servers that allowed attackers to send malicious requests to exposed ports. By targeting **open ports** (specifically 443), attackers gained unauthorized access to thousands of servers worldwide, leading to mass data breaches.


![[Packet Flow.png]]
- [x] **Table:** List common ports and their uses (HTTP, HTTPS, SSH, FTP, etc.).
![[Ports.png]]

### Key Insight
Understanding packets, protocols, and ports is the foundation of network security — attackers often exploit them, and defenders must know how to protect them.


## TCP/IP Essentials: What Every Security Professional Must Know

The **TCP/IP model** is the backbone of how the Internet works. It defines how data is packaged, addressed, transmitted, and received. As a security professional, knowing this model helps you understand where attacks can occur and how to defend against them.

The model has **four key layers**:

- **Application Layer** – Where software applications (browsers, email clients) communicate. Protocols include **HTTP, HTTPS, SMTP, FTP, DNS**.
- **Transport Layer** – Ensures reliable delivery of data. Uses **TCP (Transmission Control Protocol)** for connection-oriented communication and **UDP (User Datagram Protocol)** for faster, connectionless communication.
- **Internet Layer** – Handles addressing and routing using **IP (Internet Protocol)**. This is where **IP addresses** and **packets** come into play.
- **Network Access Layer** – The physical and data link layers that manage how data is sent over cables, Wi-Fi, or other media.

Security professionals must also understand the **TCP 3-way handshake**, which establishes a reliable connection:
1. **SYN** – The client requests a connection.
2. **SYN-ACK** – The server acknowledges and agrees.
3. **ACK** – The client confirms, and data transfer begins.

If attackers manipulate this process (e.g., through a **SYN flood attack**), they can overwhelm a target system.

### Real-World Example
In a 2018 DDoS attack against GitHub, attackers abused UDP-based services to amplify traffic. Knowing that UDP doesn’t require a handshake made this attack possible and allowed attackers to overwhelm GitHub with massive amounts of traffic.

![[SYN ACK.png]]

![[TCPIP.png]]
### Key Insight
A solid grasp of TCP/IP helps you spot suspicious traffic, understand vulnerabilities, and know where to apply defenses.

## Common Network Attacks: Sniffing, Spoofing, and Man-in-the-Middle

Understanding common network attacks is critical for identifying suspicious behavior and defending systems. Attackers often exploit weaknesses in how networks handle data.

### Sniffing
**Sniffing** is the act of intercepting and capturing network traffic. Attackers use packet-sniffing tools to read data that travels across a network — especially when it’s unencrypted.  
- Tools like **Wireshark** or **tcpdump** can capture traffic.
- On unencrypted networks, attackers can see usernames, passwords, and messages in plaintext.
- Public Wi-Fi is a common target since traffic is often unprotected.

### Spoofing
**Spoofing** is when an attacker forges data to appear as if it came from a trusted source.  
- **IP Spoofing** – Faking the source IP address to bypass filters or launch attacks.
- **ARP Spoofing** – Sending false ARP messages to trick devices into sending traffic to the attacker.
- **DNS Spoofing** – Redirecting users to malicious websites by tampering with DNS responses.

### Man-in-the-Middle (MitM)
A **Man-in-the-Middle attack** combines sniffing and spoofing. The attacker secretly relays and possibly alters communications between two parties.  
- Example: Intercepting login credentials between a victim and a website.
- Often paired with ARP spoofing or rogue Wi-Fi hotspots.
- Mitigation involves using **HTTPS** and **end-to-end encryption** to prevent tampering.

### Real-World Example
In 2017, attackers used ARP spoofing to intercept traffic inside a large company network, stealing credentials for internal systems. The breach was only discovered after unusual login patterns were detected.


![[MITM.png]]


### Key Insight
Most network attacks exploit weak or missing encryption — securing communications is the best defense.




## Simple WiFi Attacks and Tools: Exploiting WPA, Monitor Mode and Using aircrack-ng

Wireless networks are convenient but inherently more vulnerable than wired ones because data travels through the air. Attackers can capture wireless traffic without physically touching the network infrastructure. Security professionals must understand how these attacks work in order to defend against them.

### WPA/WPA2 Security
Most modern Wi-Fi networks use **WPA2** (Wi-Fi Protected Access 2) or **WPA3** for encryption. WPA2 uses **Pre-Shared Keys (PSK)** for home networks. If attackers can capture the handshake process between a client and an access point, they can attempt to **crack the password offline**.

### Monitor Mode
Network cards can operate in **monitor mode**, allowing them to capture all wireless traffic in range — not just traffic destined for that computer. This is essential for security testing.
- Tools like **airmon-ng** enable monitor mode.
- Security testers can observe authentication handshakes and probe requests.

### aircrack-ng Suite
**aircrack-ng** is a popular open-source toolset for wireless security testing. Its basic workflow:
1. Enable monitor mode on the wireless card.
2. Capture the WPA handshake (using **airodump-ng**).
3. Use **aircrack-ng** to perform a dictionary or brute-force attack against the captured handshake.
4. Recover the password if it is weak or commonly used.

### Real-World Example
In many real-world pentests, security researchers have recovered Wi-Fi passwords because organizations used weak PSKs like "company123". Once attackers gained access to the Wi-Fi network, they pivoted to internal systems.



### Key Insight
Wi-Fi security depends heavily on strong passwords and proper encryption — weak PSKs make wireless networks an easy target.

## Firewalls, NAT, and VPNs: Protecting Data in Transit

Network security relies on multiple layers of defense. Three key technologies — **firewalls**, **Network Address Translation (NAT)**, and **Virtual Private Networks (VPNs)** — help protect data as it travels across potentially hostile networks.

### Firewalls
A **firewall** is a security device or software that monitors and filters network traffic based on rules.
- **Packet-Filtering Firewalls** – Allow or block traffic based on IP addresses, ports, or protocols.
- **Stateful Firewalls** – Track ongoing connections and block unexpected packets.
- **Next-Generation Firewalls (NGFWs)** – Include deep packet inspection, intrusion detection, and application control.

Firewalls are the first line of defense, preventing unauthorized access and blocking malicious traffic.

### Network Address Translation (NAT)
**NAT** is a method that maps multiple private IP addresses inside a network to a single public IP address.
- Provides a layer of **privacy** by hiding internal devices from the Internet.
- Reduces the need for many public IP addresses.
- Also acts as a **basic security measure**, as external hosts cannot directly initiate connections to internal systems.

### Virtual Private Networks (VPNs)
A **VPN** creates a secure, encrypted tunnel between your device and a remote server.
- Protects against **eavesdropping** on public Wi-Fi.
- Masks your IP address, improving privacy.
- Commonly used by remote workers to access company resources safely.

### Real-World Example
During the COVID-19 pandemic, VPN usage skyrocketed as employees worked remotely. Organizations that lacked proper firewall configurations or VPN access faced a surge in attacks targeting exposed internal services.



### Key Insight
Firewalls, NAT, and VPNs work together to control who can access a network and ensure data stays private while in transit.

## Hands-On: Capturing and Analyzing Network Traffic with Wireshark

Wireshark is one of the most widely used tools for network analysis. It allows you to capture live network traffic, filter it, and inspect individual packets. This exercise will help you understand how data flows across a network and identify potential security issues.

### Objective
Learn how to capture network traffic, apply filters, and analyze basic packet details.

### Step-by-Step Exercise
1. **Install Wireshark**  
   - Download it from [wireshark.org](https://www.wireshark.org/).  
   - Install and open the program.

2. **Select a Network Interface**  
   - Choose your active interface (Ethernet or Wi-Fi).  
   - Click **Start Capturing** to begin monitoring traffic.

3. **Generate Traffic**  
   - Open a web browser and visit a few websites (preferably non-sensitive).  
   - Observe packets appearing in real-time.

4. **Apply Filters**  
   - Use the display filter bar to isolate specific traffic:
     - `http` → Shows only HTTP traffic.
     - `tcp.port == 443` → Shows encrypted HTTPS traffic.
     - `ip.addr == <your IP>` → Focus on your device’s traffic.

5. **Inspect Packets**  
   - Click on any packet to see details at the **Frame**, **IP**, and **TCP/UDP** layers.
   - Expand fields to observe source/destination IPs, ports, and flags.

6. **Identify Interesting Traffic**  
   - Look for patterns, repeated connections, or suspicious traffic to unknown IP addresses.
   - Note whether traffic is encrypted or not.

7. **Stop and Save Capture**  
   - Click **Stop** when done.  
   - Save the capture file (`.pcap`) for future review.

### Real-World Insight
Network administrators use Wireshark to troubleshoot connectivity issues, while security analysts rely on it to detect malicious activity such as data exfiltration or suspicious scans.



### Key Insight
Hands-on packet analysis is one of the most valuable skills for security professionals — it transforms abstract networking concepts into observable data.

### Key Takeaways

- The Internet relies on **packets, protocols, and ports** to move data between devices — attackers often exploit misconfigured or open ports.  
- **TCP/IP layers** (Application, Transport, Internet, Network Access) explain how data travels and where attacks can occur.  
- Common attacks like **sniffing, spoofing, and MitM** highlight the importance of encryption and network monitoring.  
- **Wi-Fi security** depends on strong passwords and WPA2/WPA3 encryption — weak PSKs make networks easy to crack with tools like aircrack-ng.  
- **Firewalls, NAT, and VPNs** work together to filter traffic, hide internal systems, and secure data in transit.  
- **Wireshark** is a powerful tool for capturing and analyzing network traffic, giving visibility into what is happening on a network.

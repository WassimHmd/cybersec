## Using the Command Line for Security Tasks

The **command line** is one of the most powerful tools in a security professional’s toolkit. Unlike graphical interfaces, it allows precise, scriptable, and automated control over the operating system. Security engineers often rely on the command line to inspect processes, monitor network connections, and manipulate files quickly.

Mastering basic commands is essential because many security tools (like Nmap, Metasploit, and Netcat) are designed to be used from a terminal. Learning to work efficiently in this environment will help you respond to incidents faster and understand exactly what your system is doing.

### Core Tasks on the Command Line
Some of the most common security-related tasks you’ll perform include:
- **File inspection:** Using commands like `cat`, `less`, `head`, and `tail` to read configuration files or logs.
- **Process monitoring:** Using `ps`, `top`, or `tasklist` (on Windows) to find suspicious processes.
- **Network inspection:** Using `netstat`, `ss`, or `ipconfig/ifconfig` to check open ports, active connections, and network settings.
- **Permission checks:** Using `ls -l` (Linux/macOS) or `icacls` (Windows) to inspect file permissions.

### Advantages of Command-Line Tools
- **Speed:** No need to open multiple programs—commands execute instantly.
- **Automation:** You can write scripts to repeat tasks, such as scanning logs daily.
- **Transparency:** You see exactly what happens behind the scenes.
- **Remote capability:** SSH and PowerShell remoting allow secure access to remote systems.

### Key Insight
The command line is the fastest way to interact with your system, making it an essential skill for any security professional.

---



**Real-World Example:**  
In many incident response cases, security teams first detect suspicious activity by running `netstat` or `ss` to spot unusual network connections. For example, finding an active connection to an unknown IP can reveal malware communicating with a command-and-control server.

## Password Cracking and Hashing: How Attackers Test Weak Credentials

Passwords remain a dominant authentication method, and **password cracking** is the set of techniques attackers use to discover weak or reused credentials. A practical understanding of cracking tools—especially **Hashcat**, a GPU-accelerated password cracker—helps defenders choose secure hashing algorithms and detect compromised accounts. This subsection focuses on the concepts you need and concrete `hashcat` examples you can study in a lab environment.

**Hash** — a one-way function that maps input (like a password) to a fixed-length string; systems store hashes, not plaintext.  
**Salt** — random data added to a password before hashing to prevent precomputed attacks (e.g., rainbow tables).  
**Hashcat** — a high-performance password-recovery tool that uses GPU acceleration to run many guesses per second against hash lists.

### Common cracking modes (brief)
- **Dictionary attack:** Use a wordlist of likely passwords (fast, effective for weak passwords).  
- **Mask attack:** Specify a pattern (useful when you know password structure, e.g., `?l?l?l?l?d?d` = 4 lowercase + 2 digits).  
- **Brute-force:** Try every combination — guaranteed but slow and costly.  
- **Rule-based / hybrid:** Apply transformations (rules) to dictionary words (e.g., `Password -> P@ssw0rd`).  
- **Combinator:** Concatenate words from two lists (useful for passphrases).

### Hashcat: key concepts before examples
- Hashcat identifies hash types with `-m` (e.g., `0` = MD5, `1000` = NTLM, `1800` = SHA-512).  
- Attack mode is set with `-a` (e.g., `-a 0` = straight/dictionary, `-a 3` = mask).  
- `--show` reveals cracked hashes from the potfile.  
- GPU usage makes hashcat orders of magnitude faster than CPU-only tools for many hash types; slow hashes like **bcrypt** or **Argon2** are intentionally expensive to mitigate this.

### Practical `hashcat` examples
> **Ethical reminder:** Only run these commands on hashes you are authorized to test.

1. **Straight (wordlist) attack against MD5**
```bash
hashcat -m 0 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt --show
```
- `-m 0` = MD5, `-a 0` = straight (wordlist). `--show` prints cracked entries.

2. **Mask attack for NTLM where password = 4 letters + 2 digits**
```bash
hashcat -m 1000 -a 3 hashes.txt ?l?l?l?l?d?d
```
- `-m 1000` = NTLM, `-a 3` = mask; `?l` = lowercase letter, `?d` = digit.

3. **Rule-based mutation (common mangling rules)**
```bash
hashcat -m 1800 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt -r rules/best64.rule
```
- `-m 1800` = SHA-512; `-r` applies the `best64` ruleset to mutate words.

4. **Combinator attack (two wordlists concatenated)**
```bash
hashcat -m 0 -a 1 hashes.txt dict1.txt dict2.txt
```
- `-a 1` = combinator (append words from `dict2.txt` to `dict1.txt`).

5. **Resume and show cracked results**
```bash
hashcat --session=myrun -m 1000 -a 0 hashes.txt rockyou.txt
# later, to show cracked:
hashcat -m 1000 --show hashes.txt
```

6. **Using potfile and limiting workload**
```bash
hashcat -m 0 -a 0 hashes.txt rockyou.txt --potfile-path=mycracked.pot --limit=1000000
```
- `--potfile-path` saves cracked pairs; `--limit` caps the number of attempts (useful in labs).

### Quick defensive checklist (what to do after studying these examples)
- Store passwords with **salted, slow hashes** (bcrypt, scrypt, Argon2).  
- Enforce **MFA** and strong passphrases; prefer length over complexity alone.  
- Detect high-rate authentication attempts and implement account lockouts or throttling.  
- Encourage password managers to reduce reuse and guessability.

### Key Insight
Hands-on familiarity with tools like **Hashcat** reveals how quickly weak hashes and passwords can be compromised—so always assume attackers can run large-scale, GPU-accelerated cracking when designing defenses.

## Malware Basics: Identifying and Analyzing Suspicious Files

**Malware** is malicious software designed to disrupt, damage, or gain unauthorized access to systems. Understanding malware fundamentals is critical for detecting infections early and responding effectively. Malware can take many forms — from simple viruses to sophisticated ransomware — but they all share a common goal: compromise confidentiality, integrity, or availability.

### Common Types of Malware
- **Virus:** Attaches to legitimate programs and spreads when those programs run.
- **Worm:** Self-replicates across networks without user interaction.
- **Trojan:** Disguised as a legitimate file or program to trick users into installing it.
- **Ransomware:** Encrypts data and demands payment for decryption keys.
- **Spyware/Keylogger:** Steals data by monitoring user activity and keystrokes.
- **Rootkit:** Hides malicious processes/files to evade detection.
- **Botnet client:** Turns a computer into a remotely controlled “zombie” for large-scale attacks (e.g., DDoS).

### Basic Malware Identification Techniques
- **Hash checking:** Calculate file hashes (MD5, SHA-256) and compare against known-malicious signatures.
- **Static analysis:** Inspect file metadata, strings, and headers without executing the file.
- **Dynamic analysis (sandboxing):** Safely execute suspicious files in a controlled environment and observe behavior.
- **Behavioral monitoring:** Watch for unusual system calls, network connections, or registry modifications.

Example static inspection (Linux):
```bash
file suspicious.bin
strings suspicious.bin | less
sha256sum suspicious.bin
```

Example dynamic sandboxing (Windows with Cuckoo Sandbox or VirusTotal):
- Upload file hash or sample to online sandbox.
- Review behavior reports (e.g., network traffic, dropped files, persistence methods).

### Defensive Measures
- **Use reputable antivirus/EDR solutions** with real-time scanning.
- **Apply timely patches** to OS and applications to close known vulnerabilities.
- **Least privilege:** Restrict users from running software as admin unnecessarily.
- **Network segmentation:** Limit how far malware can spread if it infects one host.

### Key Insight
Malware defense is a combination of prevention (patching, antivirus, user awareness) and early detection through careful file and behavior analysis.

---



**Real-World Example**
- The **WannaCry ransomware outbreak (2017)** spread via a Windows SMB vulnerability, encrypting hundreds of thousands of computers worldwide. Many infections could have been prevented by timely patching (MS17-010). Lesson: patch management and network segmentation are crucial in mitigating malware outbreaks.

## Scanning and Enumeration: Nmap and Basic Reconnaissance

**Scanning** — actively probing networks and hosts to discover live systems, open ports, and available services. **Enumeration** — the follow-up phase where you query discovered services for detailed information (banners, shares, user lists) to build an attack surface map. Together they form the reconnaissance stage used by both attackers and defenders.

Scanning and enumeration are foundational because they convert an unknown network into an inventory of targets and entry points. Learning controlled, authorised scanning helps you identify unnecessary exposure, prioritize remediation, and validate security controls. Tools like **Nmap** are central: they provide flexible host discovery, port probing, service fingerprinting, and scripting capabilities for automated checks.

Typical scanning workflow:
- **Host discovery:** identify which IPs respond (ping/ARP sweeps).  
- **Port scanning:** discover open TCP/UDP ports that accept connections.  
- **Service detection:** fingerprint services and versions to find outdated or vulnerable software.  
- **Enumeration:** extract detailed info (HTTP paths, SMB shares, SSH banners) to inform next steps.

Common terms to know:
- **Open port** — a port accepting connections; indicates a running service.  
- **Filtered port** — probes are blocked or dropped (usually by a firewall).  
- **Banner** — service response text that often reveals software and version.  
- **NSE (Nmap Scripting Engine)** — extensible scripts that automate checks (discovery, vuln checks, auth tests).

Practical Nmap examples (study in authorised labs):
- Host discovery on a subnet:
```bash
nmap -sn 10.0.0.0/24
```
- Fast SYN scan with version detection:
```bash
nmap -sS -sV 10.0.0.5
```
- Full TCP scan + OS detection (slower):
```bash
nmap -sS -p- -O 10.0.0.5
```
- Run NSE scripts for HTTP and SMB enumeration:
```bash
nmap -sV --script "http-enum,smb-enum-shares" 10.0.0.0/24 -oA enum_results
```

How to interpret results (practical guidance):
- Prioritize **open** ports for service review — confirm whether the service should be exposed.  
- Treat **filtered** ports as potential protections; investigate firewall rules and why filtering exists.  
- Map service **versions** to known CVEs — an outdated service often means a clear remediation path.  
- Use greppable output (e.g., `-oG`) to automate alerts for unexpected services or ports on asset inventories.

Key Insight: Systematic scanning plus careful enumeration turns unknown network assets into actionable findings that let you reduce attack surface and prioritize fixes.

**Real-World Example**
- *Mirai (2016)* — large-scale scanning of the IPv4 space identified devices with open Telnet ports and default credentials; this reconnaissance enabled massive IoT compromise and subsequent DDoS attacks. Lesson: exposed services + weak/default credentials become high-value targets when discovered at scale.

Would you like me to continue with the next subsection: **"Malware Basics: Identifying and Analyzing Suspicious Files"**?  

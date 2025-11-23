### Linux Fundamentals: Users, Filesystems, and Permissions

Linux is a **multi-user operating system**, meaning many users can interact with the same system simultaneously without interfering with each other. Each user has a **username**, a **home directory** (their personal workspace), and a **UID** (user ID) that uniquely identifies them. Users are grouped together into **groups** to simplify permission management.

The **filesystem** in Linux is organized as a single hierarchical tree starting from the **root directory `/`**. Key directories include:
- **/home** – Contains personal folders for regular users.
- **/etc** – System-wide configuration files.
- **/var** – Logs, spool files, and variable data.
- **/bin, /sbin, /usr/bin** – Executable programs and system utilities.

Permissions in Linux determine **who can read, write, or execute** files. Each file or folder has three sets of permissions:
- **Owner** – The user who owns the file.
- **Group** – The group associated with the file.
- **Others** – Everyone else on the system.

Permissions are displayed as strings like `-rw-r--r--`, where:
- **r** = read, **w** = write, **x** = execute.
- The first character indicates file type (`-` for file, `d` for directory).
- `chmod`, `chown`, and `ls -l` are common commands to manage and view permissions.

**Example:**  
If a script shows `-rwxr-x---`, it means:
- Owner can read, write, execute.
- Group can read, execute.
- Others have no access.

**Key Insight:**  
Linux security starts with understanding users, groups, and permissions — they are the foundation of all access control.

### Privilege and Access Control: Understanding Root and Sudo

Linux uses a **privilege model** to control who can perform sensitive actions. At the top of this model is the **root user**, also called the **superuser**, who has unrestricted access to the entire system. Root can read, write, and execute any file, install or remove software, and change critical configurations.

Because using root directly is risky, Linux provides **sudo** ("superuser do"), which allows a regular user to temporarily execute commands with elevated privileges. This minimizes the risk of accidental system-wide changes and helps with accountability since actions are logged under the user’s account.

Access control in Linux works by combining:
- **Discretionary Access Control (DAC):** File permissions (read/write/execute) set by file owners.
- **Mandatory Access Control (MAC):** Additional policies (e.g., SELinux, AppArmor) that restrict what processes can do, even if the file permissions allow it.

**Example:**  
Running `sudo apt update` allows a normal user to refresh system package lists without logging in as root.  

Best practices include:
- Only giving sudo access to trusted users.
- Using the `sudo` command for one-off administrative tasks rather than logging in as root.
- Reviewing `/etc/sudoers` to control who can use sudo and for which commands.

**Key Insight:**  
Root access is powerful but dangerous — sudo provides a safer, auditable way to use administrative privileges.

### System Hardening: Updates, Services, and Secure Configurations

**System hardening** is the process of reducing a Linux system’s attack surface by eliminating unnecessary risks. The first and most important step is keeping software **up to date**, as updates patch known vulnerabilities. Tools like `apt`, `dnf`, or `yum` make this easy with commands such as `sudo apt upgrade`.

Next, disable or remove **unnecessary services**. Every running service is a potential entry point for attackers. You can list active services with `systemctl list-units --type=service` and stop those you don’t need. For example, a web server doesn’t need a mail service running unless specifically required.

Secure configurations also matter:
- **Restrict SSH access** by disabling root login (`PermitRootLogin no` in `/etc/ssh/sshd_config`).
- **Use firewalls** like `ufw` or `firewalld` to limit open ports.
- **Set strong file permissions** on sensitive files like `/etc/shadow` and `/etc/passwd`.

Hardening is a continuous process — you should regularly review logs, update configurations, and check for new security advisories.

**Key Insight:**  
A hardened Linux system minimizes risk by staying updated, running only what’s necessary, and following secure configuration best practices.

### Authentication and Logging: How Linux Records Security Events

Authentication in Linux typically uses **usernames and passwords** stored in `/etc/passwd` (user info) and `/etc/shadow` (hashed passwords). Modern systems may also support **key-based authentication** (SSH keys) or centralized authentication (LDAP, Kerberos).

Linux records security-relevant events in **log files**, which are essential for auditing and incident response. The `syslog` service (or `journald` on modern systems) collects and stores messages from the kernel, services, and applications. Key log files include:
- **/var/log/auth.log** – Records login attempts, sudo usage, and authentication events.
- **/var/log/syslog** or **/var/log/messages** – General system messages.
- **journalctl** – Command-line tool to view logs stored by `systemd-journald`.

These logs help administrators detect unauthorized access attempts, failed logins, or suspicious activity. Configuring **log rotation** prevents logs from consuming too much disk space, and **remote log forwarding** can centralize logs for security monitoring.

**Example:**  
`grep "Failed password" /var/log/auth.log` can quickly reveal brute-force login attempts on SSH.

**Key Insight:**  
Authentication verifies identity, and logging creates a trail of evidence — together they are critical for detecting and investigating security incidents.

### Hands-On: Securing a Linux Machine with Basic Hardening Steps

Follow these steps to practice basic Linux hardening on a test machine or virtual machine (VM). Make sure you have **sudo access** before starting.

---

#### 1. Update the System  
Keep your system patched with the latest security updates:

```bash
sudo apt update && sudo apt upgrade -y
```

---

#### 2. Review and Disable Unnecessary Services  
List all enabled services and disable ones you don’t need:

```bash
systemctl list-unit-files --type=service --state=enabled
sudo systemctl disable <service-name>
```

---

#### 3. Secure SSH  
Edit the SSH server configuration to disable root login and enforce safer settings:

```bash
sudo nano /etc/ssh/sshd_config
```

Change or add these lines:

```text
PermitRootLogin no
PasswordAuthentication yes
```

Restart SSH to apply changes:

```bash
sudo systemctl restart ssh
```

---

#### 4. Enable a Firewall  
Activate UFW (Uncomplicated Firewall) and allow SSH access:

```bash
sudo ufw enable
sudo ufw allow OpenSSH
sudo ufw status
```

---

#### 5. Check File Permissions  
Verify sensitive system files have proper permissions:

```bash
ls -l /etc/shadow /etc/passwd
```

`/etc/shadow` should be readable only by root (`-rw-------`).

---

#### Challenge  
Create a new user, add them to the sudo group, and verify they can run administrative commands:

```bash
sudo adduser newuser
sudo usermod -aG sudo newuser
su - newuser
sudo whoami
```

The output should be:

```text
root
```

confirming the user has sudo privileges.

---

**Key Insight:**  
Hands-on hardening transforms theory into practice — every step reduces your system’s attack surface.

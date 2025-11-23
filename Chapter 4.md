# 4. Web & Application Security Basics

## How the Web Works: HTTP, HTTPS, and Sessions

The **web** is built on a simple request–response model. Your browser (the **client**) sends a **request** to a **server**, which processes it and sends back a **response**. This communication happens using **HTTP** (Hypertext Transfer Protocol), which defines how messages are formatted and transmitted.

- **HTTP (Hypertext Transfer Protocol):** A stateless protocol, meaning each request is independent and does not remember previous ones.  
- **HTTPS (HTTP Secure):** Adds encryption using **TLS/SSL**, ensuring confidentiality, integrity, and authentication. This prevents attackers from eavesdropping or tampering with data in transit.  
- **Request–Response Cycle:** Consists of an HTTP **request** (method, headers, optional body) and an HTTP **response** (status code, headers, body).  

Because HTTP is stateless, web applications use **sessions** to remember users. A **session** is a server-side mechanism to store information about a user’s activity (like being logged in) across multiple requests. Sessions are often tracked using a **session ID**, typically sent as a cookie.

### Real-World Example
In 2011, Firesheep (a Firefox extension) made it easy to hijack unencrypted HTTP sessions on public Wi-Fi. Attackers could steal session cookies and impersonate users on websites like Facebook. This incident pushed many major sites to adopt HTTPS by default.



**Key Insight:** Understanding HTTP, HTTPS, and sessions is the foundation for spotting and defending against web attacks.

## Authentication and Cookies: Keeping Users Logged In (and Safe)

**Authentication** is the process of verifying a user's identity. In web applications, this usually happens when a user logs in with a username and password. Once authenticated, the server needs a way to remember the user across multiple HTTP requests — this is where **cookies** come in.

- **Cookies:** Small pieces of data stored in the browser. They can hold session IDs or other information that tells the server who the user is.  
- **Session Cookies:** Temporary cookies that expire when the browser is closed.  
- **Persistent Cookies:** Remain on the user’s device for a set period, allowing “Remember Me” functionality.  

To keep users safe, web developers implement security controls on cookies and authentication systems:

- **Secure Flag:** Ensures cookies are sent only over HTTPS.  
- **HttpOnly Flag:** Prevents JavaScript from accessing cookies, mitigating XSS-based theft.  
- **SameSite Attribute:** Restricts cross-site cookie sending, helping prevent CSRF attacks.  
- **Multi-Factor Authentication (MFA):** Adds an extra step (like a code or biometric) to strengthen login security.  

### Real-World Example
In 2015, attackers exploited weak session management on some banking websites by reusing stolen session cookies. Because the sites lacked proper session expiration and cookie security flags, attackers could access user accounts without knowing passwords.

  

**Key Insight:** Strong authentication and secure cookie handling are critical to prevent account takeover and session hijacking.

## Introduction to OWASP Top 10: Common Web Vulnerabilities

The **OWASP Top 10** is a widely recognized list of the most critical web application security risks. Maintained by the Open Web Application Security Project (OWASP), it is updated regularly to reflect emerging threats. Knowing these risks helps developers and security professionals focus on the most common and dangerous vulnerabilities.

Here is a simplified summary of the OWASP Top 10 (2021 edition):

- **Broken Access Control:** Users can access data or functionality they shouldn’t.  
- **Cryptographic Failures:** Sensitive data is not properly encrypted or protected.  
- **Injection:** Attacker-supplied input is executed as code (e.g., SQL Injection).  
- **Insecure Design:** Flaws in architecture lead to exploitable weaknesses.  
- **Security Misconfiguration:** Unpatched systems, default credentials, or exposed services.  
- **Vulnerable and Outdated Components:** Using outdated libraries or frameworks.  
- **Identification and Authentication Failures:** Weak login systems or session handling.  
- **Software and Data Integrity Failures:** Use of untrusted software updates or CI/CD pipelines.  
- **Security Logging and Monitoring Failures:** Lack of logs or alerting prevents detecting attacks.  
- **Server-Side Request Forgery (SSRF):** Attacker tricks the server into making requests to internal systems.

### Real-World Example
In 2017, the **Equifax breach** exposed the personal data of 147 million people due to an unpatched Apache Struts vulnerability (Vulnerable and Outdated Components). This incident highlighted the importance of patch management and monitoring.



**Key Insight:** The OWASP Top 10 serves as a practical checklist for identifying and mitigating the most common web application vulnerabilities.

## SQL Injection, XSS, and CSRF: Attacks in Action

Three of the most common and dangerous web attacks are **SQL Injection (SQLi)**, **Cross-Site Scripting (XSS)**, and **Cross-Site Request Forgery (CSRF)**. Understanding how they work is essential for both attackers and defenders.

- **SQL Injection (SQLi):**  
  Occurs when untrusted input is inserted into an SQL query without proper validation or sanitization.  
  Example:  
  \`\`\`sql
  SELECT * FROM users WHERE username = 'input' AND password = 'input';
  \`\`\`
  If an attacker sends \`username=admin'--\`, they may bypass authentication.

- **Cross-Site Scripting (XSS):**  
  Happens when an application includes unvalidated user input in its output, allowing attackers to inject malicious JavaScript.  
  Example:  
  \`\`\`html
  <div>Welcome, <span id="user"><script>alert('Hacked!')</script></span></div>
  \`\`\`
  This can steal cookies, redirect users, or modify page content.

- **Cross-Site Request Forgery (CSRF):**  
  Tricks a logged-in user’s browser into sending unwanted requests on their behalf.  
  Example: A malicious site loads an image tag pointing to \`https://bank.com/transfer?amount=1000\`, causing an unintended transfer if the user is logged in.

### Mitigation Strategies
- Use **parameterized queries** or ORM frameworks to prevent SQLi.  
- Apply **input validation** and **output encoding** to stop XSS.  
- Use **CSRF tokens** and **SameSite cookies** to protect against CSRF attacks.  

### Real-World Example
In 2008, MySpace suffered from a **worm** created using stored XSS, which spread automatically by injecting malicious code into user profiles. This incident demonstrated how quickly XSS can propagate and affect millions.


**Key Insight:** SQLi, XSS, and CSRF are classic but still common attacks — understanding them is key to secure coding.

## Hands-On: Exploiting and Fixing a Simple Vulnerable Web App

In this exercise, you will intentionally exploit a vulnerable web application to see how attacks work — then fix the vulnerabilities to secure it. This hands-on practice helps build intuition about web security.

### Step 1: Set Up the Lab
1. Download and install **DVWA (Damn Vulnerable Web Application)** or use an online sandbox like **PortSwigger Web Security Academy**.
2. Start the web server and navigate to the app in your browser.
3. Set the app security level to "low" (if using DVWA).

### Step 2: Perform SQL Injection
1. Go to the "SQL Injection" page.
2. Enter `1' OR '1'='1` into the input field.
3. Observe how the application returns all users, demonstrating a successful injection.
4. Try other payloads (e.g., `1' UNION SELECT null, version()--`) to learn what data you can extract.

### Step 3: Test for XSS
1. Navigate to the "XSS (Stored)" or "XSS (Reflected)" page.
2. Input `<script>alert('XSS');</script>` into the form field.
3. Reload the page or trigger the payload and watch the alert pop up.

### Step 4: Explore CSRF
1. If available, use the "CSRF" challenge page.
2. Craft a malicious HTML form that performs an unwanted action (like changing a password).
3. Open the form in a separate browser tab while logged in — notice the action succeeds without consent.

### Step 5: Apply Fixes
- Use **prepared statements** to stop SQL injection.
- Add **input validation** and **output encoding** to prevent XSS.
- Implement **CSRF tokens** and **SameSite cookies** to block CSRF attacks.
- Retest to confirm that the vulnerabilities no longer work.



**Key Insight:** Exploiting a vulnerable app is the fastest way to understand web security issues — fixing them reinforces secure coding habits.

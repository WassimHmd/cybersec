# Chapter 1: Foundations of Cybersecurity

## Introduction

Cybersecurity protects the systems and data we rely on every day, from banking and healthcare to communication. Without it, attackers could steal information, disrupt services, and cause financial or reputational harm.

To be effective defenders, cybersecurity professionals need to understand:  
- The **threat landscape**, including who attackers are, what motivates them, and what weaknesses they exploit.  
- **Core security principles**, which define what we must protect: Confidentiality, Integrity, and Availability.  
- **Common attack types**, which help identify threats in real time.  
- **The security mindset**, which is thinking like an attacker to stay ahead.  

By the end of this chapter, you will recognize major threats, understand the CIA triad, and begin identifying security incidents.

---

## Understanding the Cybersecurity Landscape: Threats, Risks, and Defenses

Cybersecurity is a continuous battle between attackers and defenders.

### Key Terms
- **Threat:** A potential cause of harm.  
- **Vulnerability:** A weakness that can be exploited.  
- **Risk:** The chance a threat will exploit a vulnerability and the impact it would cause.  
- **Defense:** Actions taken to reduce risk, such as patching, firewalls, or monitoring.  

Threats can be external (cybercriminals, hackers, nation-state actors) or internal (employees, mistakes, misconfigurations). Strong security uses **defense in depth**, which means multiple overlapping layers of protection.

**Real-World Example:**  
- **Equifax Breach (2017):** Attackers exploited an unpatched vulnerability in a web application, exposing the personal data of 147 million people.  
  **Lesson:** Keeping systems patched and updated is critical.

**Discussion Questions:**  
1. Which is easier to control, threats or vulnerabilities? Why?  
2. Why are internal threats sometimes more dangerous than external ones?  

**Key Insight:** Cybersecurity begins with understanding how threats, vulnerabilities, and risks are connected.

---

## Core Security Principles: Confidentiality, Integrity, and Availability (CIA Triad)

The **CIA Triad** represents the three main goals of security:  
- **Confidentiality:** Ensuring information is accessible only to authorized people.  
- **Integrity:** Ensuring data remains accurate and unaltered.  
- **Availability:** Ensuring systems and data are accessible when needed.  

### Examples
- A leaked medical record is a breach of confidentiality.  
- A tampered bank transaction is a breach of integrity.  
- A DDoS attack that takes down a website is a breach of availability.  

Balancing these goals is challenging. Increasing confidentiality can reduce availability, and focusing on availability can create risks to integrity.

![[CIA Triad.png]]

**Discussion Questions:**  
1. Which CIA principle is most important for a hospital, and why?  
2. Can improving one of the CIA principles negatively affect the others?

**Key Insight:** The CIA Triad is the foundation for nearly every cybersecurity decision.

## Types of Cyber Attacks: From Phishing to Ransomware

Cyber attacks come in many forms, but most fall into a few common categories. Understanding them helps identify and defend against threats more effectively.

### Common Attack Types
- **Phishing:** Attackers trick victims into revealing credentials or clicking malicious links, usually by email.  
- **Malware:** Malicious software that can steal data, damage systems, or give attackers control.  
- **Ransomware:** Malware that encrypts files and demands payment to restore access.  
- **Denial of Service (DoS/DDoS):** Overwhelms systems with traffic, making them unavailable.  
- **Man-in-the-Middle (MitM):** Attackers intercept communications between two parties.  
- **SQL Injection:** Injecting malicious code into a database query to extract or alter data.  

### Real-World Examples
- **WannaCry (2017):** A ransomware attack that affected 200,000+ computers worldwide, disrupting hospitals and businesses.  
  **Lesson:** Keep systems updated and use offline backups.  
- **Colonial Pipeline (2021):** Ransomware disrupted fuel delivery across the U.S. East Coast.  
  **Lesson:** Critical infrastructure can be a target, and incident response planning is essential.  


![[Images/Attacks.png]]

**Discussion Questions:**  
1. Why is phishing still one of the most successful attacks despite widespread awareness?  
2. Which attack type do you think has the highest potential impact on a hospital, and why?

**Key Insight:** Recognizing attack types helps you quickly spot incidents and choose the right defenses.

## Security Mindset: Thinking Like an Attacker vs. Defender

A good cybersecurity professional learns to see systems the way an attacker would. This mindset helps identify weaknesses before they are exploited.

### Attacker Mindset
- Looks for the easiest path to compromise a system.  
- Exploits vulnerabilities such as weak passwords, unpatched software, or misconfigurations.  
- Uses creativity and persistence to bypass defenses.

### Defender Mindset
- Anticipates attacks and builds protections in advance.  
- Prioritizes critical assets and applies layered security.  
- Monitors systems to detect and respond to intrusions quickly.

Balancing these two perspectives is important. Thinking like an attacker reveals possible weaknesses, while thinking like a defender ensures you apply practical solutions to protect systems.

**Discussion Questions:**  
1. Why is it important for defenders to understand how attackers think?  
2. How can "red teaming" (simulated attacks) improve security?

**Key Insight:** Adopting an attacker’s perspective helps defenders stay one step ahead and build stronger protections.


## Hands-On: Identifying Real-World Security Incidents

In this exercise, you will analyze real security incidents to practice recognizing threats and their impact.

### Objective
Learn to spot key details about an incident: what happened, what type of attack it was, and what could have prevented it.

### Steps
1. **Choose a Recent Incident:**  
   Search online for a cybersecurity incident reported in the last year. Examples: a data breach, ransomware attack, or phishing campaign.
2. **Collect Basic Facts:**  
   - What organization was targeted?  
   - What type of attack was used?  
   - What was the impact (data stolen, systems down, financial loss)?  
3. **Classify the Attack:**  
   Decide which attack category it belongs to (phishing, ransomware, DDoS, etc.).  
4. **Identify Weaknesses:**  
   List at least one vulnerability or security gap that allowed the attack.  
5. **Propose a Mitigation:**  
   Suggest one measure that could have reduced or prevented the attack.

### Example
- **Incident:** Uber breach (2022)  
- **Attack Type:** Social engineering (phishing)  
- **Impact:** Internal tools accessed, data stolen  
- **Weakness:** Weak MFA policy  
- **Mitigation:** Stronger multi-factor authentication and employee security training

**Key Insight:** Practicing real-world analysis improves your ability to quickly assess and respond to incidents.


Web Application Security & Penetration Testing Labs

A structured repository of detailed vulnerability assessment reports, Proof of Concepts (PoCs), and remediation guides based on hands-on labs from PortSwigger Web Security Academy, TryHackMe, and other offensive security platforms.

1. Project Overview

This project documents the end-to-end methodology of identifying, exploiting, and mitigating modern web application vulnerabilities. Each report is written following industry-standard penetration testing documentation practices, bridging the gap between technical exploitation and actionable security fixes.

2. Key Objectives

• Vulnerability Analysis: Deep-dive breakdowns of root causes behind common and advanced web security flaws.
• Step-by-Step Exploitation: Clear walkthroughs detailing reconnaissance, payload crafting, and manual exploitation using tools like Burp Suite.
• Remediation & Defense: Practical code-level and architectural recommendations to patch each vulnerability.
• Professional Reporting: Practicing structured security reporting suitable for bug bounty submissions and enterprise security audits.

3. Covered Vulnerability Categories

• Injection Flaws: SQL Injection (SQLi), OS Command Injection, Server-Side Template Injection (SSTI)
• Client-Side Attacks: Cross-Site Scripting (XSS - Reflected, Stored, DOM), Cross-Site Request Forgery (CSRF), CORS Misconfigurations
• Authentication & Access Control: Broken Authentication, Insecure Direct Object References (IDOR), Privilege Escalation, JWT Attacks
• Server-Side Vulnerabilities: Server-Side Request Forgery (SSRF), XML External Entity (XXE), File Upload Vulnerabilities, Path Traversal
• Business Logic & API Security: Business Logic Flaws, Race Conditions, Information Disclosure

4. Tools & Technologies Used

• Proxy & Interception: Burp Suite Professional / Community Edition
• Scripting & Automation: Python, Bash
• Environment: Linux (Arch Linux / Kali), cURL, Browser DevTools

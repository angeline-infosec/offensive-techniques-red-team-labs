# Offensive Techniques & Red Team Labs

  <img width="324" height="161" alt="image" src="https://github.com/user-attachments/assets/69ec53ce-1a9f-469b-b403-ce2c3994807f" />


![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square)
![Defensive Security](https://img.shields.io/badge/Focus-Defensive%20Security-blue?style=flat-square)
![Beginner to Intermediate](https://img.shields.io/badge/Level-Beginner%20to%20Intermediate-green?style=flat-square)
![200+](https://img.shields.io/badge/Labs-200%2B-purple?style=flat-square)

Welcome to the Offensive Techniques & Red Team Labs! This repository contains hands-on offensive security labs, exploitation walkthroughs, and attacker-focused learning exercises completed through platforms like TryHackMe and other practical lab environments.

The goal of this repository is to document real-world attack techniques, enumeration methodologies, privilege escalation paths, PCAP investigations, and post-exploitation concepts from an offensive security perspective.

     As an aspiring SOC Analyst, understanding how attackers operate helps strengthen defensive thinking, improve threat detection capabilities, and develop a deeper understanding of attacker behavior, tactics, and common exploitation methods used in real-world environments.

---

### Content

* [h4cked](https://github.com/angeline-infosec/offensive-techniques-red-team-labs/blob/main/H4cked.md) – A hands-on PCAP forensics and exploitation challenge involving FTP brute-force analysis, PHP reverse shell deployment, privilege escalation, and rootkit identification.

* [TakeOver](https://github.com/angeline-infosec/offensive-techniques-red-team-labs/blob/main/TakeOver.md) - An external reconnaissance lab focused on subdomain enumeration, TLS certificate inspection, and virtual host analysis against a simulated target environment. Demonstrates how passive techniques like Certificate Transparency log inspection and HTTP/HTTPS behavioral analysis can expose misconfigured infrastructure without touching a single exploit.

* [LazyAdmin](https://github.com/angeline-infosec/offensive-techniques-red-team-labs/blob/main/LazyAdmin.md) - A full end-to-end web exploitation and privilege escalation lab targeting a misconfigured SweetRice CMS. Covers directory enumeration, exposed SQL backup discovery, credential extraction, authenticated PHP reverse shell upload, and Linux privilege escalation via sudo misconfiguration and writable script abuse.

* [SQL Injection](https://github.com/angeline-infosec/offensive-techniques-red-team-labs/blob/main/SQL-Injection/SQL-Injection.md) - SQL fundamentals, In-Band (Error-Based, Union-Based), Blind (Authentication Bypass, Boolean-Based, Time-Based), and Out-of-Band injection techniques, plus remediation. Practical lab walkthroughs with payloads and screenshots documented separately in [SQL-Injection-Lab.md](https://github.com/angeline-infosec/offensive-techniques-red-team-labs/blob/main/SQL-Injection/SQL-Injection-Lab.md).

* [Hacker's Holiday 2026](https://github.com/angeline-infosec/offensive-techniques-red-team-labs/tree/main/Hacker's%20Holiday%202026) (14 rooms) - A multi-room TryHackMe CTF event covering cloud credential chaining, Zip Slip path traversal, TOCTOU race conditions, prompt injection against an AI agent, and unsanitized command injection, among others.

* [Overflow the Jackpot](https://github.com/angeline-infosec/offensive-techniques-red-team-labs/tree/main/Overflow%20The%20Jackpot%20CTF) (5 tasks) - A casino-themed TryHackMe CTF room with five standalone challenges.

* [Bypass Disable Functions](https://github.com/angeline-infosec/offensive-techniques-red-team-labs/blob/main/Bypass%20Disable%20Functions.md) - A file upload bypass chained into PHP disable_functions evasion. A magic-byte-spoofed PHP file gets past image validation, then Chankro abuses mail() and LD_PRELOAD to hijack sendmail and get a reverse shell despite exec, system, and shell_exec all being disabled.

* [Sch3Ma D3Mon](https://github.com/angeline-infosec/offensive-techniques-red-team-labs/blob/main/Sch3Ma%20D3Mon.md) - Starts from a TLS-encrypted pcap. Decrypting it with a leaked session key log recovers login credentials, which lead to a SQL injection in a marketplace search field. The injection reaches lib_mysqludf_sys.so's sys_eval(), turning a data-only injection into OS command execution, used to decrypt GPG-protected receipts and locate and defang a ransomware sample built with a hardcoded encryption key.

* [PHP2Shell](https://github.com/angeline-infosec/offensive-techniques-red-team-labs/blob/main/PHP2Shell.md) -  A PHP runtime vulnerability (CVE-2026-109618/109619), not an application bug. An out-of-memory bailout during session.upload_progress handling leaves a dangling pointer that a follow-up request can reoccupy, first to leak server memory and defeat ASLR, then to overwrite a destructor pointer and get system() called, giving unauthenticated RCE against a page with no login, upload feature, or application code involved.
  
* [OhSINT](https://github.com/angeline-infosec/offensive-techniques-red-team-labs/blob/main/OhSINT.md) - Easy OSINT room that starts from a single image. Exiftool metadata gives a username, which leads to his X, GitHub and blog accounts, and a BSSID from one of his posts resolves to an SSID and location through WiGLE.
  
* [Prompt Injection](https://github.com/angeline-infosec/offensive-techniques-red-team-labs/blob/main/Prompt%20Injection.md) - A TryHackMe room on attacking an autonomous AI agent that runs the Wareville Christmas calendar. The agent's visible chain-of-thought reveals its available functions, and the unprotected get_logs function leaks the token needed to call reset_holiday and restore the calendar

* [Password Cracking](https://github.com/angeline-infosec/offensive-techniques-red-team-labs/blob/main/Password%20Cracking.md) - A TryHackMe room on cracking a password-protected PDF and ZIP file. pdfcrack and John the Ripper (via zip2john) recover both passwords from rockyou.txt, followed by the process and GPU telemetry that would detect offline password cracking in a monitored environment.





More offensive security and red team simulations will be added soon!

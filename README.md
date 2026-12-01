# Mediroza Hospital | Penetration Testing Report

## Web Application Security Assessment

**Project:** Mediroza Hospital Security Assessment  
**Focus:** Web Reconnaissance, Information Gathering, Hidden PDF Discovery & Password Security Testing  
**Target:** Mediroza Hospital Web Application  
**Training:** NetworkWalks Cybersecurity  
**Assessment Type:** Educational Security Testing

---

## Overview

This repository documents a web security assessment of the Mediroza Hospital website. The assessment involved reconnaissance, website technology identification, login-page examination, hidden PDF discovery, and password security testing on PDF documents using the NetworkWalks Password Cracking Tool.

The project demonstrates practical cybersecurity skills related to web reconnaissance, information gathering, document security, and password recovery.

## Objectives

- Perform web reconnaissance and information gathering.
- Identify website technologies and security mechanisms.
- Examine the hospital login page.
- Investigate hidden and accessible PDF files.
- Extract PDF password hashes.
- Perform password security testing using the NetworkWalks Password Cracking Tool.
- Test different wordlists during password recovery.
- Document the assessment with screenshots and observations.

## Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Network scanning and service discovery |
| WhatWeb | Web technology fingerprinting |
| WAFW00F | Web Application Firewall detection |
| cURL | HTTP requests and response inspection |
| Browser Developer Tools | Web application and cookie inspection |
| NetworkWalks Hash Calculator | PDF hash extraction |
| NetworkWalks Password Cracking Tool | Password recovery and dictionary-based testing |
| JTR Default Password List | Wordlist used during password testing |

---

## Assessment Workflow

### 1. Web Reconnaissance

Initial reconnaissance was performed to gather information about the target website, identify technologies, and understand its externally visible infrastructure.

**Tools used:** Nmap, WhatWeb, WAFW00F

**Evidence:**

- `reconnaissance using nmap.png`
- `Reconnaissance using whatweb.png`
- `reconnaissance using WAFW00F.png`

### 2. Login Page Assessment

The hospital login interface was examined to observe the authentication page and its accessible functionality.

**Evidence:**

- `medirozahospitallogin.png`

### 3. Hidden PDF File Discovery

Testing was conducted to investigate accessible and potentially hidden PDF resources on the web application.

**Evidence:**

- `hiddenpdffiles.png`

### 4. PDF Hash Extraction

Password-protected PDF files were examined, and their hashes were extracted for password security testing.

**Evidence:**

- `firstpdffilecode.png`
- `data of firstpdf.png`

### 5. Password Security Testing

The extracted PDF hashes were tested using the NetworkWalks Password Cracking Tool. Password recovery attempts involved testing a built-in wordlist and subsequently using an external wordlist.

**Evidence:**

- `2nd pdf password.png`
- `2nd pdf patient report.png`
- `3rd pdf password.png`
- `3rd pdf patient report.png`

The exercise demonstrated the importance of password strength and wordlist selection during dictionary-based password testing.

---

## Repository Structure

```text
Mediroza-Hospital-Pentesting/
│
├── 2nd pdf password.png
├── 2nd pdf patient report.png
├── 3rd pdf password.png
├── 3rd pdf patient report.png
├── Reconnaissance using whatweb.png
├── data of firstpdf.png
├── firstpdffilecode.png
├── hiddenpdffiles.png
├── medirozahospitallogin.png
├── reconnaissance using WAFW00F.png
├── reconnaissance using nmap.png
└── README.md
```

---

## Findings & Observations

The assessment covered the following areas:

- Website reconnaissance and technology fingerprinting
- Network and service discovery
- Login interface examination
- Hidden PDF resource discovery
- PDF hash extraction
- Password security testing
- Wordlist-based password recovery
- Document accessibility and security observations

The screenshots included in this repository provide supporting evidence of the assessment activities.

---

## Learning Outcomes

Through this practical assessment, I gained hands-on experience in:

- Understanding web reconnaissance methodologies
- Using Nmap for network discovery
- Identifying website technologies using WhatWeb
- Detecting web application firewalls using WAFW00F
- Investigating accessible web resources
- Understanding PDF password hashes
- Performing dictionary-based password security testing
- Comparing wordlist effectiveness
- Understanding the importance of strong passwords and document protection

---

## Disclaimer

This project is intended strictly for educational purposes and cybersecurity training. Security testing should only be performed on systems for which explicit authorization has been granted. The techniques documented here should be used responsibly and within the permitted scope of testing.

---

**Author:** Abhishek Jain  
**Training:** NetworkWalks Cybersecurity  
**Domain:** Cybersecurity | Web Application Security | Penetration Testing

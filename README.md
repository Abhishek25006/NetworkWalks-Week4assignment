# Mediroza Hospital | Penetration Testing Report

## Web Application Security Assessment

**Project:** Mediroza Hospital Security Assessment  
**Focus:** Web Reconnaissance, Information Gathering, Hidden File Discovery, and Password Security Testing  
**Target:** Mediroza Hospital Web Application  
**Assessment Type:** Educational Security Testing  
**Training:** NetworkWalks

---

## Overview

This repository documents the penetration testing activities performed during a security assessment of the Mediroza Hospital web application. The assessment focuses on reconnaissance, identifying exposed resources, examining web application behavior, and analyzing password-protected PDF files.

The objective is to understand the application's publicly accessible attack surface and document potential security weaknesses discovered during testing.

## Objectives

- Perform web reconnaissance and information gathering.
- Identify technologies and services associated with the target.
- Analyze web application accessibility and login functionality.
- Investigate potentially exposed or hidden PDF files.
- Examine password-protected documents.
- Perform password security testing using the NetworkWalks Password Cracking Tool.
- Document observations and screenshots from the assessment.

## Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Network scanning and service discovery |
| WhatWeb | Web technology fingerprinting |
| WAFW00F | Web Application Firewall detection |
| cURL | HTTP requests and response inspection |
| Browser Developer Tools | Web application and cookie inspection |
| NetworkWalks Password Cracking Tool | Password security testing and password-protected PDF assessment |

## Assessment Workflow

### 1. Web Reconnaissance

Initial reconnaissance was performed to gather information about the target website, its technologies, and publicly accessible resources.

**Evidence:**
- `reconnaissance using nmap.png`
- `Reconnaissance using whatweb.png`
- `reconnaissance using WAFW00F.png`

### 2. Login Page Assessment

The hospital web application's login interface was examined to understand its authentication functionality and identify areas requiring further security review.

**Evidence:**
- `medirozahospitallogin.png`

### 3. Hidden File Discovery

Testing was conducted to investigate accessible resources and potentially exposed PDF files.

**Evidence:**
- `hiddenpdffiles.png`

### 4. PDF Password Security Testing

Password-protected PDF documents were examined as part of the assessment. Password security testing was conducted using the **NetworkWalks Password Cracking Tool** to assess the password protection of the discovered documents.

**Evidence:**
- `firstpdfcode.png`
- `data of firstpdf.png`
- `2nd pdf password.png`
- `2nd pdf patient report.png`
- `3rd pdf password.png`
- `3rd pdf patient report.png`

The objective of this phase was to examine PDF password protection, evaluate password strength, and understand document security.

## Repository Structure

```text
Mediroza-Hospital-Pentesting/
│
├── medirozahospitallogin.png
├── hiddenpdffiles.png
├── reconnaissance using nmap.png
├── reconnaissance using WAFW00F.png
├── Reconnaissance using whatweb.png
├── firstpdfcode.png
├── data of firstpdf.png
├── 2nd pdf password.png
├── 2nd pdf patient report.png
├── 3rd pdf password.png
├── 3rd pdf patient report.png
└── README.md
```

## Findings & Observations

The assessment covered the following areas:

- Web reconnaissance and technology fingerprinting
- Network and service discovery
- Login page examination
- Hidden PDF resource investigation
- PDF password security testing
- Document exposure and access-control review

Detailed observations and testing evidence are documented through the screenshots included in this repository.

## Disclaimer

This project is intended for educational purposes and cybersecurity learning. Security testing should only be conducted on systems for which explicit authorization has been granted. No testing should be performed against systems outside the defined scope of authorization.

---

**Author:** Abhishek Jain  
**Training:** NetworkWalks  
**Domain:** Cybersecurity | Web Application Security | Penetration Testing

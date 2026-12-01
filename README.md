# NetworkWalks Week 4 Assignment — Mediroza General Hospital Pentest

**Batch:** B082
**Author:** Abhishek ([@Abhishek25006](https://github.com/Abhishek25006))
**Target:** `https://medirozahospital.com` (training lab)
**Classification:** Educational / Confidential

## Overview

This repository documents a guided web application penetration test performed against the Mediroza General Hospital patient portal as part of the NetworkWalks training program. The assessment follows a full attack chain — from reconnaissance through authentication bypass to sensitive data exposure — and this README indexes the supporting evidence screenshots captured during testing.

## Attack Chain Summary

1. Reconnaissance revealed hidden directories via `robots.txt` and fingerprinting tools
2. The patient login page was found vulnerable to username enumeration and SQL injection
3. SQL injection was used to bypass authentication
4. Patient PDF reports were retrieved and their passwords cracked
5. Metadata and backup files led to exposure of confidential company data

## Evidence Index

### 1. Reconnaissance

| Screenshot | Description |
|---|---|
| `reconnaisance using nmap.png` | Port/service scan of the target using Nmap |
| `reconnaisance using WAFW00F.png` | WAF fingerprinting using WAFW00F |
| `Reconnaisance using whatweb.png` | Technology stack fingerprinting using WhatWeb |

![Nmap recon](reconnaisance%20using%20nmap.png)
![WAFW00F recon](reconnaisance%20using%20WAFW00F.png)
![WhatWeb recon](Reconnaisance%20using%20whatweb.png)

### 2. Login Page & Authentication Bypass

| Screenshot | Description |
|---|---|
| `medirozahospitallogin.png` | Patient portal login page at `/patient/login.php` |
| `hiddenpdffiles.png` | Hidden patient report files discovered after bypassing authentication |

![Login page](medirozahospitallogin.png)
![Hidden PDF files](hiddenpdffiles.png)

### 3. Patient Report Extraction & Password Cracking

| Screenshot | Description |
|---|---|
| `firstpdffilecode.png` | Encrypted PDF (report 1) — raw/hash view before cracking |
| `data of firstpdf.png` | Decrypted contents of patient report 1 |
| `2nd pdf password.png` | Cracked password for patient report 2 |
| `2nd pdf patient report.png` | Decrypted contents of patient report 2 |
| `3rd pdf password.png` | Cracked password for patient report 3 |
| `3rd pdf patient report.png` | Decrypted contents of patient report 3 |

![First PDF code](firstpdffilecode.png)
![First PDF data](data%20of%20firstpdf.png)
![2nd PDF password](2nd%20pdf%20password.png)
![2nd PDF report](2nd%20pdf%20patient%20report.png)
![3rd PDF password](3rd%20pdf%20password.png)
![3rd PDF report](3rd%20pdf%20patient%20report.png)

## Findings Summary

| # | Vulnerability | Location | Risk |
|---|---|---|---|
| 1 | Username enumeration via inconsistent login error messages | `/patient/login.php` | Medium |
| 2 | SQL injection enabling authentication bypass | `/patient/login.php` | Critical |
| 3 | Encrypted patient PDF reports accessible post-bypass | `/patient/reports/` | High |
| 4 | Weak PDF passwords, crackable via wordlist attack | `patient_report_*.pdf` | High |
| 5 | Sensitive metadata embedded in patient-facing PDF files | `patient_report_3.pdf` | Medium |
| 6 | Forgotten backup directory with directory listing enabled | `/old/` | Critical |
| 7 | Confidential staff/shareholder data in plaintext SQL backup | `/old/mediroza_db_backup_2019.sql` | Critical |

A full write-up of each finding, impact, and remediation guidance is available in the accompanying pentest report document.

## Disclaimer

This repository and its contents document a training exercise performed in an authorized lab environment as part of the NetworkWalks penetration testing program. These techniques must never be applied to any system without explicit written permission from its owner.

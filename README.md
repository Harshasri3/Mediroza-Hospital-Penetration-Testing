# Mediroza General Hospital - Penetration Testing Report

**Networkwalks Week 4 | Black-Box Web Application Assessment**

## Project Overview

This repository documents a black-box web application penetration-testing exercise conducted as part of the Networkwalks Week 4 cybersecurity assessment.

The assessment focused on identifying authentication weaknesses, examining password-protected PDF documents and investigating the exposure of a legacy database backup.

The project demonstrates a structured penetration-testing workflow, from initial application assessment to evidence collection, security analysis and report preparation.

## Assessment Information

| Category | Details |
|---|---|
| Project | Mediroza General Hospital |
| Assessment | Networkwalks Week 4 |
| Testing Type | Black-Box Web Application Penetration Testing |
| Environment | Kali Linux (VMware) |
| Primary Tools | John the Ripper, pdf2john, qpdf, ExifTool |
| Report Author | Pogula Harsha Sri |
| Report Date | 27 November 2026 |

## Objectives

- Examine the application's authentication mechanism.
- Identify potential SQL injection vulnerabilities.
- Identify password-protected patient-report documents.
- Assess PDF password protection through offline password-recovery testing.
- Examine PDF metadata for additional information.
- Investigate the legacy `/old/` directory.
- Identify sensitive information exposed through a database backup.
- Document findings and recommend remediation measures.

## Assessment Workflow

### 1. SQL Injection and Authentication Bypass

Examined the application's login functionality and identified an SQL injection vulnerability that allowed authentication to be bypassed.

### 2. Patient Report Discovery

Identified three password-protected patient-report PDF documents within the authenticated application area.

### 3. PDF Password Recovery

Used PDF analysis tools to extract password hashes and performed offline password-recovery testing using John the Ripper.

Successfully recovered and verified the passwords for all three PDF documents.

### 4. PDF Metadata Investigation

Examined PDF properties and metadata and identified a reference to a legacy database backup stored in an old directory.

### 5. Legacy Directory Investigation

Investigated the `/old/` directory and identified a publicly accessible database backup:

`mediroza_db_backup_2019.sql`

### 6. Database Backup Analysis

Examined the backup's database structure and identified:

- Staff-related information, including employee and salary fields.
- Shareholder-related information, including ownership and shareholding fields.

### 7. robots.txt Review

Reviewed the website's `robots.txt` file and identified the following directory entries:

- `/patient/`
- `/staff/`
- `/old/`

The investigation demonstrated that crawler restrictions do not replace server-side access controls.

## Findings Summary

| Finding | Severity |
|---|---|
| SQL Injection Leading to Authentication Bypass | Critical (Provisional) |
| Weak Password Protection on Patient Reports | High (Provisional) |
| Publicly Accessible Legacy Database Backup | Critical (Provisional) |

Severity ratings are provisional and should be interpreted according to the assessment's risk-rating criteria.

## Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Testing environment |
| Web Browser | Application assessment and resource review |
| pdfinfo | PDF properties and encryption inspection |
| pdf2john | PDF password hash extraction |
| John the Ripper | Offline password recovery |
| qpdf | PDF document processing |
| ExifTool | Metadata examination |
| pdftotext | PDF text extraction |
| grep / strings | Content searching |


## Key Learning Outcomes

- Understanding SQL injection and authentication bypass.
- Understanding PDF encryption and password security.
- Performing offline password-recovery analysis.
- Examining document metadata for investigative clues.
- Understanding the security risks of publicly accessible database backups.
- Identifying the limitations of robots.txt as a security mechanism.
- Preparing structured penetration-testing findings and remediation recommendations.

## Report

The detailed assessment report, including the methodology, execution workflow, findings, impact and remediation recommendations, is available in the `Report/` directory.

---

**Author:** Pogula Harsha Sri

**Project:** Networkwalks Week 4 - Penetration Testing
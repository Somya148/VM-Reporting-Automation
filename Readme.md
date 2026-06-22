# Vulnerability Management Reporting Automation

## Overview

This project automates the analysis of vulnerability scan reports and generates executive-level security reports using Python.

The solution processes Qualys/Nessus-style vulnerability data, identifies critical findings, calculates remediation metrics, highlights priority vulnerabilities, and generates a multi-sheet Excel dashboard for security teams and management.

---

## Features

### Vulnerability Analysis

- Counts vulnerabilities by severity (Critical, High, Medium, Low)
- Calculates total vulnerability exposure

### Remediation Metrics

- Tracks Fixed vs Open vulnerabilities
- Calculates remediation rate

### Critical Vulnerability Reporting

- Identifies all Critical vulnerabilities
- Extracts CVE, title, hostname, and status information

### Priority Vulnerability Identification

- Highlights Critical and High vulnerabilities that remain unresolved
- Supports risk-based remediation prioritization

### Asset Risk Visibility

- Identifies the most vulnerable assets
- Helps security teams focus remediation efforts

### Executive Reporting

- Generates multi-sheet Excel reports
- Includes Dashboard, Summary, Critical Vulnerabilities, and Priority Vulnerabilities
- Provides visual dashboards for management reporting

---

## Technologies Used

- Python
- Pandas
- OpenPyXL
- Excel Reporting
- Vulnerability Management Concepts
- CVE Analysis
- Remediation Tracking

---

## Project Structure

```text
vm-automation-project/

├── Data/
│   └── sample_qualys_report.csv

├── Reports/
│   └── Executive_Report_YYYY-MM-DD.xlsx

├── vulnerability_report.py

├── summary_report.txt

├── requirements.txt

└── README.md
```

---

## Sample Metrics Generated

- Total Vulnerabilities
- Critical Findings
- High Findings
- Medium Findings
- Low Findings
- Fixed Findings
- Open Findings
- Remediation Percentage

---

## Sample Dashboard Output

The generated Excel dashboard provides:

- Vulnerability Severity Distribution
- Executive Summary Metrics
- Critical Vulnerability Report
- Priority Vulnerability Report
- Remediation Tracking Metrics

---

## Skills Demonstrated

- Vulnerability Management
- Security Reporting Automation
- Security Data Analysis
- Python Automation
- Risk-Based Prioritization
- Excel Dashboard Generation
- Cybersecurity Reporting

---

## Future Enhancements

- SLA Breach Tracking
- CVSS-Based Risk Scoring
- Automated Email Reporting
- Qualys API Integration
- Nessus API Integration
- ServiceNow Ticket Creation
- Vulnerability Trend Analysis
- Cloud Security Findings Integration

---

## Author

Somya

Cybersecurity Professional | Threat & Vulnerability Management

Tools: Qualys VMDR, Qualys Cloud Agent, Qualys Policy Compliance, Nessus, Microsoft Defender, Wiz

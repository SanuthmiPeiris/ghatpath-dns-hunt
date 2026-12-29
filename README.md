# Task 3: Threat Hunt in DNS Logs

**Torodo Cyber Security Internship | Sanuthmi Peiris**

## Project Overview

This project investigates suspicious DNS activity within the fictional
network of Ghatpath Coach Lines. The investigation focuses on identifying
potential security threats through DNS log analysis, behavioural analysis,
device attribution and evidence-based threat detection.

The investigation covers seven days of network activity from
16 November to 22 November 2026.

## Investigation Objectives

- Analyse DNS logs from head office and depot networks.
- Identify the most frequently requested domains.
- Identify the most active network devices.
- Remove duplicate and damaged records.
- Filter known legitimate services.
- Detect suspicious DNS beaconing behaviour.
- Provide evidence-based security recommendations.

## Tools and Technologies

| Technology | Purpose |
|---|---|
| Python | DNS log processing and threat detection |
| Microsoft Excel | Reporting and data visualisation |
| OpenPyXL | Automated Excel report generation |
| Visual Studio Code | Python development |
| GitHub | Project documentation and reporting |

## Investigation Summary

| Metric | Result |
|---|---:|
| Total Parsed DNS Records | 120,662 |
| Damaged Lines | 5 |
| Duplicate Records Removed | 57 |
| Valid Unique Records | 120,605 |
| Devices Observed | 87 |
| Known Services | 17 |
| Known Service Queries | 95,004 |
| Unlisted Queries | 25,601 |
| Unique Unlisted Domains | 442 |
| Potential Beaconing Findings | 1 |

## Investigation Methodology

### 1. Data Collection and Processing

Processed compressed DNS logs containing JSON and key-value
formatted records from two DNS resolvers.

### 2. Data Cleaning

Removed exact duplicate records, excluded damaged entries,
normalised domain names and standardised timestamps to
India Standard Time (IST).

### 3. Device Attribution

Correlated DNS requests with DHCP lease history and asset
inventory records to identify the device responsible for
each request at the corresponding time.

### 4. Legitimate Service Filtering

Compared DNS requests against the supplied list of known
services and reviewed the IT change log to reduce false positives.

### 5. Behavioural Threat Detection

Analysed repeated DNS requests using query frequency,
time intervals and communication consistency to identify
potential automated beaconing activity.

## Key Finding – Suspected DNS Beaconing

| Evidence | Result |
|---|---|
| Affected Device | BGM-CTR-02 |
| Location | Belagavi Depot |
| Suspicious Domain | cdn-mirror-sync.example |
| Total DNS Queries to Domain | 1,562 |
| First Observed (IST) | 17 November 2026, 14:25:07 |
| Last Observed (IST) | 22 November 2026, 23:59:12 |
| Median Interval | 297.11 seconds |
| Timing Consistency | 99.94% |
| Share of Device DNS Activity | 50.02% |
| Classification | Suspected DNS Beaconing |

The investigation identified highly regular DNS requests
occurring approximately every five minutes.

The observed activity occurred both before and after a
documented computer restart. The domain was absent from
the known services list, and the documented IT changes
did not explain the behaviour.

The pattern is consistent with potential automated beaconing.
Further endpoint investigation is required to establish
whether malware is responsible.

## Security Recommendations

- Preserve relevant forensic evidence.
- Investigate running processes and scheduled tasks.
- Review endpoint and network security logs.
- Assess the need for endpoint isolation.
- Evaluate domain blocking following security validation.
- Implement monitoring for unusual periodic DNS activity.

## Investigation Report

The Excel workbook contains five worksheets:

1. Executive Summary
2. Top 20 Domains
3. Top 10 Devices
4. DNS Filtering and Data Cleaning
5. Threat Findings and Recommendations

### [Download the Excel Investigation Report](https://raw.githubusercontent.com/SanuthmiPeiris/ghatpath-dns-hunt/main/Sanuthmi_Peiris_Task_3_DNS_Threat_Hunt.xlsx)

## Skills Demonstrated

- Cybersecurity Threat Hunting
- DNS Log Analysis
- Network Traffic Analysis
- Python Automation
- DHCP Lease Correlation
- Data Cleaning and Validation
- Behavioural Anomaly Detection
- False Positive Reduction
- Security Incident Reporting
- Data Visualisation

## Data Handling

This investigation uses a synthetic dataset provided for
educational purposes by Torodo.

The repository contains the final investigation report and
project documentation. Raw DNS logs and original network
datasets are excluded from this public repository.

---

## Author

**Sanuthmi Peiris**

BSc (Hons) Computer Security  
University of Plymouth | NSBM Green University  
Cyber Security Intern – Torodo

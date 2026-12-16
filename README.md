# Nessus Vulnerability Assessment Labs

This repository contains four Nessus lab reports completed for the Cybersecurity Academy Luxembourg curriculum. The reports document authorized vulnerability scans performed in virtual lab environments using Nessus Essentials, Kali Linux, DVWA and Metasploitable 2.

## Author

**Ciprian Alexandru**

- LinkedIn: [Ciprian Alexandru](https://www.linkedin.com/in/ciprian-alexandru-dusmanescu-51495730/)
- Program: Cybersecurity Academy Luxembourg
- Main repository: `dlh-cyber_security`

## Lab Reports

| Report | Lab environment | Work performed |
|---|---|---|
| [`task0.pdf`](task0.pdf) | DVWA on Ubuntu Server, scanned from Kali Linux | Web application scan with the Nessus Web Application Tests template, followed by result analysis and remediation recommendations. |
| [`task1.pdf`](task1.pdf) | Metasploitable 2 at `192.168.56.101` | Credentialed SSH local audit, including Nessus credential configuration, sudo privilege setup and comparison with an unauthenticated scan. |
| [`task2.pdf`](task2.pdf) | Metasploitable 2 at `192.168.56.101` | Side-by-side comparison of Basic Network Scan and Web Application Tests, including duration, finding counts and severity differences. |
| [`task3.pdf`](task3.pdf) | Metasploitable 2 at `192.168.56.101` | Vulnerability remediation planning, risk prioritization, post-remediation re-scan and management reporting. |

## Lab Details

- **Scanner:** Tenable Nessus Essentials
- **Scanner host:** Kali Linux
- **Web target:** DVWA on Ubuntu Server
- **Network target:** Metasploitable 2 (`192.168.56.101`)
- **Severity standard:** CVSS, including CVSS v3.0 for the template comparison
- **Core practices:** scan configuration, credentialed auditing, finding verification, prioritization and remediation

## Report Topics

### Web Application Assessment

`task0.pdf` covers a Nessus Web Application Tests scan of DVWA. It documents target preparation, the Low security level, scan setup, identified findings, screenshots and remediation-oriented analysis.

### Credentialed Local Audit

`task1.pdf` documents SSH credential setup for the `msfadmin` account and the local checks performed by a credentialed Nessus scan. The report distinguishes local visibility from the limitations of a network-only scan.

### Scan Template Comparison

`task2.pdf` compares the Basic Network Scan and Web Application Tests templates against the same Metasploitable 2 host. The comparison includes scan duration, total findings and severity distribution.

### Remediation and Re-scan

`task3.pdf` applies a vulnerability-management lifecycle: discover, prioritize, remediate, verify and report. It includes planned fixes for Samba, VNC, rlogin and legacy SSL protocol findings, followed by re-scan and risk reporting.

## Repository Structure

```text
nessus/
├── task0.pdf
├── task1.pdf
├── task2.pdf
├── task3.pdf
└── README.md
```

## Learning Objectives

1. Configure Nessus vulnerability scans for web and network targets.
2. Use credentials to improve local system visibility.
3. Compare scan templates and interpret different finding sets.
4. Apply CVSS severity and operational risk to remediation decisions.
5. Produce evidence-based vulnerability assessment reports.
6. Verify remediation by performing a follow-up scan.

## Disclaimer

The reports describe authorized training exercises performed in isolated laboratory networks. Reproduce these procedures only against systems you own or are explicitly authorized to assess.

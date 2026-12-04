# Authorized Reconnaissance of a Small Online Store with reNgine

## Project Overview

This project presents a practical security reconnaissance assessment using **reNgine v2.2.0**, an open-source automated reconnaissance framework for web applications.

The study focuses on identifying publicly exposed information, endpoints, technologies, and potential security weaknesses in a real online store hosted on Vercel, with the website owner's written authorization.

The project also documents the technical challenges encountered during deployment, particularly a Python dependency mismatch involving `kombu` and `redis-py`, and explains how the issue was resolved.

## Objectives

- Understand the externally exposed attack surface of an online store.
- Discover publicly accessible pages and endpoints.
- Identify visible technologies and HTTP security configurations.
- Perform controlled, low-rate vulnerability scanning using Nuclei.
- Troubleshoot reNgine deployment and background task execution.
- Analyze and document automated reconnaissance results.
- Demonstrate responsible and authorized security testing.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| reNgine v2.2.0 | Automated reconnaissance |
| Nuclei | Template-based vulnerability scanning |
| Amass | Reconnaissance tooling |
| Docker | Containerized deployment |
| Django | Web application backend |
| Celery | Background task execution |
| Redis | Message broker |
| PostgreSQL | Database |
| Nginx | Reverse proxy |
| Ubuntu 26.04.1 LTS | Virtual machine operating system |
| Oracle VirtualBox 7.2.22 | Virtualization |
| Windows 11 | Host operating system |

## Project Environment

The experimental environment consisted of:

- **Host OS:** Windows 11
- **Processor:** Intel Core i7-12700H
- **RAM:** 16 GB
- **Virtualization:** Oracle VirtualBox 7.2.22
- **Guest OS:** Ubuntu 26.04.1 LTS
- **Virtual CPUs:** 4
- **Guest RAM:** 8 GB
- **Virtual Disk:** 100 GB
- **reNgine Version:** v2.2.0

## Dependency Troubleshooting

During the initial deployment, scans failed to start due to an incompatibility between `kombu` and `redis-py`.

### Identified Issue

The application used:

- `redis-py==5.0.3`
- An incompatible newer version of `kombu`

This caused Celery workers to restart repeatedly and generated HTTP 500 errors when attempting to start scans.

### Resolution

The issue was resolved by pinning compatible dependency versions:

```text
kombu==5.4.2
amqp==5.3.1
billiard==4.2.1
```

The affected web application and Celery images were rebuilt, and the services were restarted.

### Verification

After applying the fix:

- Celery workers responded successfully.
- Worker restart count remained at zero during verification.
- The scan interface no longer returned HTTP 500 errors.
- A complete reconnaissance scan was successfully executed.

## Scan Configuration and Results

The authorized assessment used a low request rate to minimize impact on the target website.

### Scan Scope

Included:
- Endpoint discovery
- Screenshots of publicly accessible pages
- Technology detection
- HTTP security-header detection
- Directory discovery at a low rate
- Nuclei vulnerability scanning at a low rate

Excluded:
- Port scanning
- Subdomain enumeration
- Exploitation
- Denial-of-service testing
- Heavy-load testing
- Unauthorized access or modification of data

### Scan Summary

| Metric | Result |
|---|---|
| Scan Status | Completed |
| Scan Duration | Approximately 23 minutes |
| Target Count | 1 |
| Total Findings | 19 |
| Critical | 1 |
| High | 0 |
| Medium | 0 |
| Low | 0 |
| Informational | 18 |

### Main Findings

The reconnaissance results included:

- WebAuthn/Passkey authentication bypass detection.
- Missing or unconfigured HTTP security headers.
- Technology detection using Wappalyzer.
- SSL/TLS certificate information.
- TLS version detection.
- Wildcard TLS certificate information.
- Wildcard DNS configuration detection.
- SSL certificate DNS names.
- SSL/TLS security profiling.

**Important:** The Critical WebAuthn/Passkey detection is an automated scanner result and has not been independently verified. It must not be considered a confirmed exploitable vulnerability. Manual verification is required.

The 18 informational findings may include repeated detections and should not be interpreted as 18 distinct vulnerabilities.

## Documentation

The complete project report is available in this repository:

**`rengine.pdf`**

It contains:

- Project motivation and background.
- reNgine architecture and capabilities.
- Experiment objectives and authorization scope.
- Deployment environment.
- Dependency troubleshooting and resolution.
- Scan configuration and results.
- Dashboard screenshots and findings.
- Limitations, lessons learned, and ethical considerations.
- References and technical resources.

## Security and Ethical Considerations

This project was conducted with the website owner's written permission.

All reconnaissance activities were restricted to the authorized hostname and performed at a low request rate.

No exploitation, port scanning, subdomain enumeration, or denial-of-service testing was performed.

Automated findings should be manually verified before being treated as confirmed vulnerabilities. Sensitive information and credentials are intentionally excluded from the report.

## References

- [reNgine GitHub Repository](https://github.com/yogeshojha/rengine)
- [reNgine Documentation](https://rengine.wiki)
- [OWASP Amass](https://github.com/owasp-amass/amass)
- [ProjectDiscovery Nuclei](https://github.com/projectdiscovery/nuclei)

## Authors

**Essam Saed Essam Muwahed**

Cyber Security Program  
An-Najah National University

**Jehad M. Hamamreh**

Wireless Intelligent Systems Laboratory (WISLAB)  
Wireless Research Center, Antalya Bilim University

---

*Academic Security Research Project – 2026*

*This project is intended for educational and authorized security assessment purposes only.*

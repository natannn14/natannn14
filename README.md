# Natã Borges

**Computer Engineering student · Looking for a SOC / Blue Team internship or junior role**

![SOC](https://img.shields.io/badge/SOC-Blue%20Team-blue)
![Wazuh](https://img.shields.io/badge/Wazuh-SIEM-green)
![Azure](https://img.shields.io/badge/Microsoft%20Azure-Cloud%20Security-blue)
![Python](https://img.shields.io/badge/Python-Automation-yellow)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-T1110-red)

Computer Engineering undergraduate at IF Goiano (expected 2029),
based in Goiânia,
Brazil. I run home labs on SSH brute-force detection, Azure
configuration checks, and security gates in CI. Each one lists its evidence
and its limits.

> **Targeting:** SOC / Blue Team internship and junior roles, remote
> or in Goiânia. Also studying cloud security and DevSecOps.

## Featured Projects

### [blue-team-soc-lab](https://github.com/natannn14/blue-team-soc-lab)
Wazuh SIEM at home with a custom rule for SSH brute force (T1110),
tested with an attack I simulated myself, and Active Response blocking the
source. Testing showed that a login after that alert raised no new alert. CI
loads the rules in a real Wazuh engine and checks the result. The repo has the
fix for that gap; its README says whether my server has it. Also here: a small
Linux hardening audit, a packet capture report, and an incident response playbook.

### [azure-cloud-security-labs](https://github.com/natannn14/azure-cloud-security-labs)
Read-only Python audit for broad RBAC roles, SSH/RDP open to the
internet, and weak storage settings, plus a Bicep template for a network
security group, virtual network, storage account, and Key Vault. Deployed once on
2026-12-31, audited, and deleted about 4.5 hours later. There was no VM,
so no rule was tested with real traffic.

### [devsecops-appsec-lab](https://github.com/natannn14/devsecops-appsec-lab)
Vulnerable and fixed versions of the same functions, with CI gates:
Semgrep, Gitleaks, and Trivy. CI also feeds the secret and
Dockerfile gates bad examples to show that they fail. The functions are
unit-tested; no running application was attacked.

### How AI was used
Since mid-December 2026, most code in these labs has been written with AI assistants
under my direction, and I merge every pull request. Each
README says what the AI did and what I did.

## Skills and Evidence

Only what a repository above can show:

| Area | What I did | Evidence |
| :--- | :--- | :--- |
| SIEM / Detection | Wazuh install, custom T1110 rule, `wazuh-logtest` cases on my server | blue-team-soc-lab `reports/`, `evidence/` |
| Triage / Response | Triage of my own simulated attack; playbook and fictional practice cases | blue-team-soc-lab `reports/`, `playbooks/` |
| Network analysis | tcpdump capture of DNS and HTTP on my laptop | blue-team-soc-lab `reports/` |
| Cloud security | One Azure deployment, audit, and teardown, with AI running the commands I approved | azure-cloud-security-labs `evidence/` |
| CI security gates | Semgrep, Gitleaks, and Trivy, built with AI | devsecops-appsec-lab `.github/workflows/` |

## Experience and Focus

- **Blue Team & SOC operations:** alert triage, incident response,
  evidence collection, timeline reconstruction, log analysis
  (Microsoft Purview, Wazuh), EDR management (Bitdefender
  GravityZone), vulnerability lifecycle tracking (CVE/CVSS).
- **Networking & perimeter:** firewall administration (FortiGate,
  SonicWall, pfSense), Cloud Secure Edge / ZTNA, IPsec/SSL VPNs,
  packet analysis (TCP/IP, DNS, HTTP/HTTPS), email authentication
  (SPF, DKIM, DMARC).
- **Systems & identity:** Linux hardening, Windows Server and
  Microsoft Entra ID (MFA, Conditional Access), Python automation.
- **Frameworks:** MITRE ATT&CK, NIST CSF, NIST SP 800-61, CIS
  Controls, ISO/IEC 27001, LGPD, PCI-DSS.

## Certifications and Community

- Cisco Networking Academy: Introduction to Cybersecurity (2026)
- ISO/IEC 27001 course completed
- Google Cybersecurity Certificate (Coursera), in progress
- Hackers do Bem, in progress
- Microsoft Azure front lead, Cloud Computing Club (C³) at IF Goiano

## Currently

- Next lab step: applying the fix for that detection gap on my Wazuh server.
- Studying toward cloud and security certifications through free
  programs, with a focus on SOC-relevant skills first.

## Connect

- **Portfolio:** [natannn14.pages.dev](https://natannn14.pages.dev)
- **LinkedIn:** [linkedin.com/in/nataborgess](https://www.linkedin.com/in/nataborgess)
- **Email:** borgesnatan412@gmail.com
- **Location:** Goiânia, Goiás, Brazil · Remote or Goiânia hybrid/on-site

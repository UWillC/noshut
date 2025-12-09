# TOOLS_VERSIONS

## 1. ADMIN WORKSTATIONS

### 1.1 Primary Admin Laptop

- OS: [e.g. Windows 11 Pro 23H2 / Ubuntu 22.04]
- Shells:
  - PowerShell: [version]
  - Bash: [version, if relevant]
- Remote access tools:
  - [SecureCRT / PuTTY / VS Code SSH / mRemoteNG]

### 1.2 Other Devices

- [Optional: jump hosts, management VMs, etc.]

---

## 2. LANGUAGES & RUNTIMES

### 2.1 Python

- Python versions:
  - [e.g. 3.11.7 on laptop]
  - [e.g. 3.10.x on automation server]
- Key libraries:
  - netmiko: [version]
  - paramiko: [version]
  - requests: [version]
  - ncclient: [version]
  - [others]

### 2.2 PowerShell

- PowerShell Core on laptop: [version]
- Windows PowerShell on servers: [version]
- Important modules: [if any]

---

## 3. AUTOMATION & IAC

### 3.1 Ansible

- Version: [e.g. 2.16.x]
- Control node OS: [e.g. RHEL / Ubuntu + version]
- Cisco-related collections:
  - cisco.ios: [version]
  - cisco.iosxr: [version]
  - cisco.nxos: [version]
  - community.general: [version]
- Inventory type: [static YAML / dynamic / something else]

### 3.2 Other Tools (if used)

- Terraform:
  - Version: [version]
  - Providers: [Cisco / cloud providers / etc.]
- Custom tools / micro-SaaS:
  - [Tool name] – [short description, tech stack, current version]

---

## 4. NETWORKING TOOLS

- Wireshark: [version]
- Nmap: [version]
- iperf/iperf3: [where available, version]
- Packet capture appliances: [if any]

---

## 5. MONITORING / LOGGING

- SNMP monitoring: [tool + version]
- NetFlow/sFlow/IPFIX collector: [platform]
- SIEM / log management: [platform + version]

---

## 6. CONNECTIVITY & ACCESS LIMITATIONS

### 6.1 Internet Access

- Admin laptop:
  - [Direct / via proxy / restricted]
- Automation/management servers:
  - [No Internet / limited / proxy-only]

### 6.2 Repository Access

- Git:
  - Hosting: [GitHub / GitLab / on-prem]
- Package repos:
  - Python (pip): [direct / proxy / internal mirror]
  - OS updates: [WSUS, local repo, etc.]

### 6.3 Other Limitations

- [e.g. must use bastion/jump host for production SSH]
- [e.g. privileged access through PAM]

# NETWORK_ENV

## 1. ORGANIZATION AND ENVIRONMENT TYPE

- Organization type: [e.g. enterprise / service provider / campus / data center operator]
- Business / mission criticality: [e.g. 24/7 mission-critical / high / medium]
- Regulatory / compliance context: [e.g. STIG / ISO 27001 / internal standard]

### 1.1 Main Sites

- [SITE_A_NAME] – [role, e.g. Primary Data Center / HQ]
- [SITE_B_NAME] – [role, e.g. DR Data Center / Regional Office]
- [SITE_C_NAME] – [role, e.g. Remote site / Branch]

---

## 2. MAIN NETWORK ZONES AND SEGMENTS

### 2.1 Management Networks

- Address ranges: [e.g. 10.10.0.0/16]
- Purpose: [e.g. device management, out-of-band where applicable]
- Notes: [special security rules]

### 2.2 User / Campus Networks

- Address ranges: [e.g. 10.20.0.0/16]
- User types: [office staff, engineers, guests]
- Notes: [voice/data separation, NAC, etc.]

### 2.3 Server / Data Center Networks

- Address ranges: [e.g. 10.30.0.0/16]
- Purpose: [applications, DBs, storage]
- Notes: [storage VLANs, vMotion, etc.]

### 2.4 DMZ / Exposed Services

- Address ranges: [e.g. 10.40.0.0/24]
- Purpose: [internet-facing apps, partner access]
- Notes: [firewall zones, proxies]

### 2.5 Remote Access / VPN

- VPN types: [AnyConnect / IPsec site-to-site / SSL VPN]
- Termination devices: [ASA / FTD / ISR]
- Notes: [split tunneling, posture, MFA]

---

## 3. CORE NETWORK SERVICES

### 3.1 DNS

- Platform: [Windows DNS / BIND / appliance]
- Primary servers: [IP list or description]
- Notes: [split DNS, forwarders]

### 3.2 DHCP

- Platform: [Windows / Cisco / other]
- Scope ownership: [who gives addresses for which segments]

### 3.3 NTP

- Time sources: [internal / external / GPS]
- NTP hierarchy: [which devices are stratum 1/2, etc.]

### 3.4 AAA

- Platform: [Cisco ISE / TACACS+ / RADIUS]
- AAA usage: [network devices / VPN / Wi-Fi / all]

### 3.5 Logging / Monitoring

- Syslog / SIEM: [platform + where devices log]
- Performance monitoring: [SNMP tool, NetFlow, etc.]

---

## 4. NETWORK TECHNOLOGIES AND DESIGN PATTERNS

### 4.1 Routing

- Internal protocols: [OSPF / EIGRP / IS-IS]
- External routing: [BGP with ISPs / partners]
- General design: [single-area / multi-area / hub-and-spoke, etc.]

### 4.2 Segmentation

- L2: [VLAN strategy]
- L3: [VRFs / VRF-lite]
- Security segmentation: [SGTs / ACL strategy]

### 4.3 High Availability

- Core: [stacking / VSS / SVL / chassis pairs]
- WAN: [dual providers / dual CPE / SD-WAN]
- Firewalls: [active/standby, active/active, cluster]

---

## 5. NAMING AND ADDRESSING CONVENTIONS

### 5.1 Device Naming

- Pattern: [e.g. SITE-ROLE-NUMBER]
- Examples:
  - [EXAMPLE_1]
  - [EXAMPLE_2]

### 5.2 VLAN/VRF Naming

- VLAN naming: [pattern + examples]
- VRF naming: [pattern + examples]

### 5.3 IP Addressing

- General approach: [per-site blocks / per-role blocks]
- Reserved ranges: [for future, lab, management]

# CONSTRAINTS

## 1. CHANGE MANAGEMENT

- All production changes MUST:
  - be linked to an approved change ticket (RFC) in [SYSTEM_NAME].
  - follow the defined change procedure and templates.
- Standard maintenance windows:
  - [DAY(S)] [TIME RANGE] local time for regular changes.
  - [DAY(S)] [TIME RANGE] for high-risk changes (if applicable).
- Emergency changes:
  - [how they are handled, who approves]

### 1.1 Prohibited Actions (Change Management)

- Reloading core or edge devices during business hours (except approved emergency).
- Large-scale changes without:
  - backup,
  - test plan,
  - rollback plan.
- Making unplanned changes directly on production devices without documentation.

---

## 2. SECURITY CONSTRAINTS

- AAA:
  - Must always be enabled pointing to [AAA_SYSTEM], with local fallback for break-glass only.
- Logging:
  - All network devices must send logs to [LOG_SYSTEM] at [IP/hostname].
- Management access:
  - SSH only (no Telnet).
  - HTTPS only for web.

### 2.1 Prohibited Actions (Security)

- Creating persistent local admin accounts without expiration and documentation.
- Using “permit ip any any” in production firewall/security policies, unless explicitly approved as an exception.
- Disabling core security features (AAA, logging, inspection) as a “quick fix”.

---

## 3. AVAILABILITY & HA RULES

- Critical devices (core, edge firewalls, VPN gateways) are deployed in HA pairs:
  - [Describe HA mode: stacking / clustering / active-standby, etc.]
- When changing HA pairs:
  - Prefer changing one node at a time.
  - Verify sync/replication status before and after changes.

### 3.1 Prohibited Actions (Availability)

- Simultaneous disruptive changes on both members of an HA pair.
- Removing redundancy (links or devices) in production without risk assessment and approval.

---

## 4. ENVIRONMENTS

- PRODUCTION:
  - Description: [what runs here, criticality]
  - Rules: [changes only through change management, etc.]
- PRE-PROD / STAGING:
  - Description: [similarity to PROD, purpose]
- LAB:
  - Description: [freedom to experiment, what is allowed here]

---

## 5. TECHNICAL LIMITATIONS

- Hardware limitations:
  - [e.g. certain platforms cannot be upgraded beyond version X.Y.Z]
- Software support:
  - [e.g. feature ABC not supported on platform/OS]
- External dependencies:
  - [e.g. MPLS/ISP constraints, partner networks]

---

## 6. ORGANIZATIONAL LIMITATIONS (OPTIONAL)

- Team capacity:
  - [e.g. night work must be doable by 1 to 2 people]
- Skills:
  - [e.g. no in-house expertise on technology X: avoid heavy dependency]
- Vendor/support constraints:
  - [e.g. must stay within vendor-supported code trains only]

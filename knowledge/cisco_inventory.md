# CISCO_INVENTORY

> One row = one class of devices with the same role, platform and OS version.  
> Group devices where possible.

---

## 1. ROUTING & SWITCHING

| ID | Site        | Role           | Platform / Model   | Family   | OS / Image Type | Exact Version   | License / Feature Set       | Notes                         |
|----|-------------|----------------|--------------------|---------|-----------------|-----------------|-----------------------------|-------------------------------|
| R1 | [SITE_A]    | Core           | [C9500-24Y4C]      | Catalyst| IOS XE          | [17.9.4a]       | [Network Advantage]         | [e.g. StackWise Virtual]      |
| R2 | [SITE_A]    | Distribution   | [C9300-48P]        | Catalyst| IOS XE          | [17.6.5]        | [DNA Essentials]            | [Access switch uplinks]       |
| S1 | [SITE_B]    | Access         | [C9200-48P]        | Catalyst| IOS XE          | [17.3.6]        | [Network Essentials]        | [PoE for phones/APs]          |

---

## 2. SECURITY / VPN

| ID  | Site      | Role             | Platform / Model | OS / Image | Exact Version | Licenses / Features              | Notes                          |
|-----|-----------|------------------|------------------|-----------|--------------|----------------------------------|--------------------------------|
| FW1 | [SITE_A]  | Edge Firewall    | [Firepower 21xx] | FTD       | [VERSION]    | [Threat / URL / VPN licenses]    | [Active/Standby]               |
| ASA1| [SITE_A]  | VPN Gateway      | [ASA 55xx]       | ASA OS    | [VERSION]    | [AnyConnect licenses]            | [Legacy / migration planned]   |

---

## 3. WIRELESS

| ID   | Site      | Role         | Platform / Model | OS / Image | Exact Version | Licenses           | Notes                     |
|------|-----------|--------------|------------------|-----------|--------------|--------------------|---------------------------|
| WLC1 | [SITE_A]  | WLC          | [9800-CL]        | IOS XE    | [VERSION]    | [DNA Advantage]    | [Number/type of APs]      |

---

## 4. CONTROLLERS & PLATFORMS

| ID    | Name           | Type                 | Exact Version | Role                     | Notes                             |
|-------|----------------|----------------------|--------------|--------------------------|-----------------------------------|
| DNAC1 | [DNAC_NAME]    | Cisco DNA Center     | [VERSION]    | Automation & assurance   | [Physical/VM, scale, status]      |
| ISE1  | [ISE_NAME]     | Cisco ISE            | [VERSION]    | AAA / posture            | [Base/Plus/Apex licenses]         |
| FMC1  | [FMC_NAME]     | Firepower Mgmt Ctr   | [VERSION]    | FTD management           | [Central policy, logging]         |

---

## 5. OTHER / LEGACY DEVICES

| ID   | Site      | Role         | Platform / Model | OS / Image | Version       | Notes (e.g. retirement plan)     |
|------|-----------|--------------|------------------|-----------|--------------|----------------------------------|
| L1   | [SITE_X]  | Legacy router| [MODEL]          | [IOS]     | [VERSION]    | [To be decommissioned by DATE]   |

# MASKING MAP: EXAMPLE (invented values only)

This is what a filled `knowledge/local/masking-map.local.md` looks like, built for `sample-running-config.txt` in this folder. Every value is fictional. Your real map goes in `knowledge/local/` and is never committed.

| Code | Category | Real value | Stand-in (addresses only) | Status | Note |
|---|---|---|---|---|---|
| SITE-01 | site | Riverbend | | active | also "Riverbend Campus", site code `rvb` |
| SITE-02 | site | Oakfield | | active | site code `oak` |
| HOST-01 | hostname | rvb-core-sw01 | | active | |
| HOST-02 | hostname | oak-dist-sw02 | | active | also the FQDN under DOMAIN-01 |
| CUST-01 | customer | Bluefin Logistics | | active | also "Bluefin" |
| VNAME-01 | vlan name | FINANCE-USERS | | active | VLAN 110 |
| VNAME-02 | vlan name | CCTV-OAKFIELD | | active | VLAN 120 |
| PUBIP-01 | public ip | 203.0.113.8/29 | 192.0.2.8/29 | active | ISP handoff |
| PUBIP-02 | public ip | 2001:db8:4a1::/64 | 2001:db8:ffff::/64 | active | ISP handoff IPv6 |
| DOMAIN-01 | domain | riverbend.example.net | | active | |

Not in the map on purpose: `enable secret`, user secrets, the SNMP community and the TACACS+ key. Secrets are always `[REDACTED]`, never mapped.

`MGMT` (VLAN 900) is left unmasked in this example to show that only listed values are masked.

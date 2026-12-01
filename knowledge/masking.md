# MASKING

This file is a template. It explains the masking categories and the code format. It holds **no real values**.

Your real map lives in `knowledge/local/masking-map.local.md`. That path is ignored by git (`knowledge/local/` and `*.local.md` in `.gitignore`). Check it before you add anything:

```bash
git check-ignore -v knowledge/local/masking-map.local.md
# expected: .gitignore:<line>:knowledge/local/   knowledge/local/masking-map.local.md
```

No output means the file is **not** ignored. Fix `.gitignore` before you write a single real value.

The rules the assistant follows are in `CLAUDE.md`, section 8.

---

## 1. What masking covers

Masking keeps your real names out of the assistant's answers and out of every file it writes. It does **not** stop text you paste from reaching the model: that text is already in the session. If a name must not reach the model at all, replace it with its code before you paste.

---

## 2. Categories

Turn a category on by listing at least one entry for it in your local map. The first five are the core set; the rest are optional.

| Code prefix | Category | Examples of what it covers |
|---|---|---|
| `SITE` | Site | Site, building, campus or data center names, site codes inside hostnames |
| `HOST` | Hostname | Device hostnames, FQDNs, names in `description`, `banner`, `logging host`, CDP/LLDP output |
| `CUST` | Customer / organization | Customer, tenant, partner and business unit names, VRF names that contain them |
| `VNAME` | VLAN name | VLAN names and SVI descriptions (the VLAN ID itself is not masked unless you add it) |
| `PUBIP` | Public address | Public IPv4/IPv6 addresses and prefixes, provider handoff addresses |
| `PRIVIP` | Private address (optional) | RFC 1918 ranges, if your addressing plan is itself sensitive |
| `DOMAIN` | Internal domain (optional) | DNS domains, AD domains, search domains |
| `PERSON` | Person (optional) | Names, email addresses and phone numbers in descriptions or contacts |
| `CIRCUIT` | Circuit ID (optional) | Provider circuit IDs, account numbers |
| `SERIAL` | Serial number (optional) | Chassis and module serial numbers |
| `ASN` | Public AS number (optional) | Your own or a customer's public AS numbers |

### Always redacted, never mapped

Secrets do not get codes and never go into the map. The assistant replaces them with `[REDACTED]` whether or not you have a map:

- passwords, `enable secret`, local user secrets
- SNMP community strings and SNMPv3 keys
- TACACS+ and RADIUS keys
- IPsec and wireless pre-shared keys
- routing protocol authentication keys (OSPF, BGP, EIGRP, HSRP, VRRP)
- private keys, certificates, API tokens

If you pasted one by mistake, it is in the session transcript. Rotating it is your call under your own policy.

---

## 3. Code format

- `PREFIX-NN`: the category prefix from the table, a hyphen, a two-digit number (`SITE-01`, `HOST-12`, `CUST-03`). Use three digits once a category passes 99.
- Uppercase, no spaces, no hint of the original (not `HOST-NYC-01`).
- **Stable.** A code is never renumbered, reused or reassigned. When a value goes away, keep its line and mark it `retired`.
- Codes stand for real values you have. They are different from the `[PLACEHOLDER]` style in `CLAUDE.md`, which marks values nobody has given yet.

**Address stand-ins (optional).** For `PUBIP` and `PRIVIP` you can add a stand-in from a documentation range, so the assistant can still do subnet math: IPv4 `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` (RFC 5737), IPv6 `2001:db8::/32` (RFC 3849). Keep the prefix length the same. Without a stand-in the assistant writes the code.

---

## 4. Map format

Create `knowledge/local/masking-map.local.md` and copy this skeleton into it. One row per real value.

```markdown
# MASKING MAP (local, never commit)

| Code | Category | Real value | Stand-in (addresses only) | Status | Note |
|---|---|---|---|---|---|
| SITE-01 | site | [real site name] | | active | |
| HOST-01 | hostname | [real hostname] | | active | |
| CUST-01 | customer | [real customer name] | | active | |
| VNAME-01 | vlan name | [real VLAN name] | | active | |
| PUBIP-01 | public ip | [real prefix] | [documentation prefix, same length] | active | |
```

A filled example with invented names is in `examples/masking/masking-map.example.md`.

---

## 5. Adding an entry

1. Run `git check-ignore -v knowledge/local/masking-map.local.md` and confirm the path is ignored.
2. Add a row with the next free number in that category. Do not fill gaps left by retired codes.
3. Add the forms the value takes in your configs as extra rows with the same code if they differ a lot (short hostname and FQDN, site code and site name).
4. When the assistant marks a value `(new)` in an answer, it tells you where it found it. Approve the entry and it adds the row to your local map, or add it yourself.

---

## 6. Checking your own work

Before you commit or share anything produced in this repo:

```bash
# every real value from your map, one per line, in a file outside the repo
grep -rniF -f ~/masking-values.txt --exclude-dir=.git --exclude-dir=local --exclude-dir=TMP . && echo "FOUND ORIGINALS" || echo "clean"
```

Keep that values file outside the repository, or inside `knowledge/local/`.

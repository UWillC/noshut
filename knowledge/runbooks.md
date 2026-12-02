# RUNBOOKS

> Each runbook describes a repeatable procedure.
> Use a consistent structure.
>
> **Numbering.** Number local runbooks from `RB-100` up. `RB-001` to `RB-099` are reserved for the generic runbooks shipped in `runbooks/`. An ID is never reused.
>
> **Two formats.** This file shows a light structure for short procedures. For changes with a point of no return (erase, reload, upgrade), prefer the phased format in `runbooks/README.md` (phases with `Step | Command | Verification | Rollback` tables and gates); the shipped `RB-001` in `runbooks/` is the reference example.

---

## RB-101: Standard Access Switch Change

**Purpose**

- [Short description: e.g. replace or upgrade an access switch with minimal impact]

**Scope**

- Applies to:
  - [Device types, models, sites]
- Does NOT apply to:
  - [Exceptions]

**Preconditions**

- Approved change ticket: [required/optional].
- In maintenance window: [yes/no – describe].
- Backups:
  - Latest config backups available in [SYSTEM_X].

**Pre-checks**

1. Verify device reachability (ping/SSH).
2. Collect current state:
   - `show version`
   - `show running-config`
   - [other relevant commands].
3. Check HA/stack status if applicable:
   - [e.g. `show switch`, `show redundancy`].

**Implementation Steps**

1. [Step 1 – e.g. apply baseline config]
2. [Step 2 – verify uplinks]
3. [Step 3 – migrate access ports]
4. [etc.]

**Post-checks**

1. Verify interfaces and routing:
   - [relevant show commands]
2. Verify monitoring/logging:
   - Device visible and healthy in monitoring tools.
3. Verify user impact:
   - [e.g. sample clients in each VLAN can reach key services]

**Rollback Plan**

- Conditions for rollback:
  - [what triggers rollback]
- Steps:
  1. [Restore previous configuration or switch back to old device]
  2. [Revert routing/ports]
  3. [Re-verify pre-change state]

**Notes / Known Issues**

- [Known vendor bugs, quirks, typical pitfalls]
- [Links to internal wiki / vendor docs]

---

## RB-102: Adding a New VLAN End-to-End

[Repeat the same structure: Purpose, Scope, Preconditions, Pre-checks, Implementation, Post-checks, Rollback, Notes]

---

## RB-103: Troubleshooting Loss of Connectivity to Server X

[Same structure, but with richer troubleshooting steps]

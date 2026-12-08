# Runbooks

Generic, vendor-level procedures that ship with noshut. They are written from scratch for no particular network: every hostname is invented, every address comes from documentation ranges (IPv4 `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` from RFC 5737, IPv6 `2001:db8::/32` from RFC 3849), and every secret is a placeholder such as `<your-secret>`.

They are starting points, not your procedure. Copy one into `knowledge/local/` (or a `*.local.md` file), adapt it to the platforms and versions in your own inventory, and test it in a lab before you rely on it. The assistant treats these files like any other general vendor knowledge: useful structure, never a fact about your environment (`CLAUDE.md`, section 4).

## Index

| ID | Title | Platform | Status |
|---|---|---|---|
| [RB-001](RB-001-factory-reset.md) | Factory reset of an access switch | Cisco IOS / IOS XE | Draft, not lab-tested |
| [RB-002](RB-002-software-upgrade.md) | Software upgrade of a switch | Cisco IOS / IOS XE | Draft, not lab-tested |

Planned: RB-003 management VLAN and SSH, RB-004 NTP, RB-005 TACACS+.

## Numbering

- `RB-001` to `RB-099` are reserved for the generic runbooks in this folder.
- Number your own runbooks (in `knowledge/local/runbooks.md` or `*.local.md` files) from `RB-100` up, so a shipped runbook and one of yours never share an ID. The same rule is in `knowledge/runbooks.md`, the setup skill and `CLAUDE.md` section 4.
- An ID is never reused. A runbook that is replaced stays in the index, marked `Retired`, with a pointer to its successor.
- File name: `RB-NNN-short-slug.md`, lowercase slug with hyphens.

## Format

Every runbook in this folder uses the same sections, in this order. RB-001 is the reference example; copy its skeleton for a new one.

1. **Header table.** ID, title, platform, runbook version, status, last reviewed.
2. **Purpose and scope.** What the procedure achieves, what it applies to and what it does not.
3. **Prerequisites and risk.** Access, approvals, backups, impact, and a short risk table (risk, effect, mitigation).
4. **Procedure.** Phases, each one an action table with `Step | Command | Verification | Rollback`, ending with a gate: the output to check before the next phase. Pre-checks and the configuration backup are always phase 1.
5. **Rollback.** When to roll back and how, for each point of no return.
6. **Notes.** Version differences, pitfalls, and the list of `[VERIFY]` items.
7. **Appendix (optional).** Alternative paths that only some readers need, such as a ROMMON recovery.

## Conventions

- Placeholders in square brackets (`[HOSTNAME]`, `[IMAGE_FILE]`) are values you supply. Secrets use angle brackets (`<your-secret>`) and are never written down for real.
- Every command block that contains a placeholder or a documentation address starts with a line such as `! swap [HOSTNAME], 192.0.2.10 before applying`. The line is a reminder, not a block: `!` is a comment in IOS, so a pasted block still runs every line that has no placeholder.
- Blocks with destructive commands are typed one command at a time, never pasted. A command is destructive when it reloads the device, deletes files or asks for confirmation, for example `delete`, `erase`, `write erase`, `reload`, `factory-reset`, `install activate`, `install abort`, `install rollback`, `install remove` and `archive download-sw`. They say so in a line above the block and in a `! destructive: type one command at a time, do not paste` line inside it. Pasted lines would land as answers to the confirmation prompts.
- `[VERIFY]` marks a command, keyword or behavior that differs between platforms or releases. Check it against `show version`, the release notes or the vendor configuration guide for your exact release before you use it.
- Commands are written for a console or SSH session that you run. The assistant never connects to devices (see `CLAUDE.md`, section 1).

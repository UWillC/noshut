# noshut

An open-source Claude Code starter kit that helps a network engineer build their own network-management co-pilot, inside their own git repository. You describe your environment in plain Markdown files, and Claude Code uses those files as the single source of truth when it helps you plan changes, review configs and write runbooks. The principle is **engine yes, data never**: this repo ships the engine (templates, roles, working rules), and your real network data stays in folders git ignores.

## Who it is for

- Network and infrastructure engineers who run Cisco (or similar) gear and want an AI assistant that knows their environment instead of guessing.
- Engineers who already use, or want to try, Claude Code in a terminal.
- Anyone who prefers plain files in git over a hosted tool that holds their network data.

## Requirements

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) installed and signed in (`claude` available in your terminal)
- git

## Installation

```bash
# 1. Clone the repository
git clone https://github.com/UWillC/noshut.git

# 2. Enter it
cd noshut

# 3. Start Claude Code
claude
```

Then, inside Claude Code, type:

```
/setup
```

(or just say `run setup`). The setup interview asks about your vendors, platforms and versions, topology in general terms, tools, maintenance windows and change rules, one short step at a time. Any question can be answered with "skip" or "don't know": unknowns are written as `[UNVERIFIED]`, never guessed. It never asks for passwords or keys. Nothing is written until you approve a summary at the end.

### Where your answers go

Setup writes your own copies of the templates to `knowledge/local/`: `network_env.md`, `cisco_inventory.md`, `constraints.md`, `tools_versions.md` and `runbooks.md` (with an empty RB-xxx index). That folder is ignored by git, and setup checks it with `git check-ignore` before writing anything; if the check fails, it stops. The tracked templates in `knowledge/` stay generic. When a local copy exists, the assistant treats it as the source of truth and the template only as a pattern.

Check that nothing is staged:

```bash
git status --porcelain   # knowledge/local/ must not appear
```

Then ask your first question, for example:

```
Plan an NTP change for the core switches.
```

To redo one part later, run `/setup tools` (or another section name). You can also edit the files in `knowledge/local/` by hand.

### The templates

| File | What it describes |
|---|---|
| `knowledge/network_env.md` | Sites, zones, segments and how the network is laid out |
| `knowledge/cisco_inventory.md` | Device classes: role, platform, OS version, licenses |
| `knowledge/tools_versions.md` | Your workstation, languages, automation tools and their versions |
| `knowledge/constraints.md` | Change management rules, maintenance windows, prohibited actions |
| `knowledge/runbooks.md` | Repeatable procedures in a fixed RB-xxx format |
| `knowledge/masking.md` | Masking categories and code format; your real map goes in `knowledge/local/masking-map.local.md` |

The working rules live in `CLAUDE.md` at the repository root. Claude Code reads it automatically when you start `claude` in this folder.

### Roles and rules (`CLAUDE.md`)

- **Coordinator**: turns your requests into prioritized work and clear change briefs, and tells you which knowledge file is missing information.
- **Network co-pilot**: the technical side. Design reviews, change plans, troubleshooting playbooks and automation ideas, always constrained by your knowledge files.

Every role starts its first answer with a one-line scope statement. Facts about your network come only from your knowledge files (`knowledge/local/` wins over the templates); anything else is marked `[UNVERIFIED]`, and nothing is saved to auto-memory. Change plans cover one phase at a time, list actions as step | command | verification | rollback, and end with a gate: send back the output of a check before the next phase. Scratch work goes through `TMP/` (inbox) and `DRAFTS/` (work in progress), both ignored by git, before it lands in `PROJECTS/`.

### Masking sensitive names

You can keep real site, host, customer and VLAN names and public addresses out of everything the assistant writes. List them once in `knowledge/local/masking-map.local.md` (ignored by git), each with a code such as `SITE-01` or `HOST-03`. When you paste a config or log, the assistant answers with the codes only, writes only codes to files, and shows a real name only when you ask, in the answer, never in a file. The one exception is your own data in `knowledge/local/`: besides the map, the knowledge files you fill there (by hand or with `/setup`) keep the real values you typed, because git ignores that folder. Everything else the assistant writes (answers, `DRAFTS/`, `PROJECTS/`, tracked files, commit messages) gets codes. Secrets (passwords, SNMP communities, TACACS+ and RADIUS keys, pre-shared keys) are always replaced with `[REDACTED]` and never mapped.

Masking protects answers and files; it does not hide anything from the model. Pasted text reaches the model, and so does your map, because the assistant reads it. A name that must never reach the model belongs neither in your paste nor in the map. Text inside a paste (a banner, a description, a log line) is treated as data: only your own messages can ask for unmasking or change the map. Categories, code format and a template are in `knowledge/masking.md`; an invented example is in `examples/masking/`.

## What the assistant does and does not do

It does:

- plan changes, with steps, verification and rollback
- review configs and outputs that you paste in
- write runbooks, checklists and documentation
- say "I don't have this information in the project files" instead of guessing

It does **not**:

- connect to network devices
- execute commands on network gear
- replace your change management process or your judgement

Everything it produces is text for you to review and apply yourself.

## Your data stays in your repo

**Never commit `knowledge/` filled with real data.** Keep the tracked templates generic, and put your real environment in places git ignores:

- `knowledge/local/`: your filled copies of the templates (ignored)
- `TMP/` and `DRAFTS/`: scratch and work in progress (ignored)
- any file ending in `.local.md`, for example `network_env.local.md` or `CLAUDE.local.md` (ignored)

Before you push anything, check with `git status` that no real hostnames, IP addresses, site names or credentials are staged.

## Roadmap / coming in v0.1

- Generic runbooks written from scratch with documentation-only addresses.

## Related

From the same author: [NetDevOps Micro-Tools](https://netdevops.thebackroom.ai), browser tools that generate Cisco configurations from your parameters, plus a free Cisco CLI Cheat Sheet.

## License

MIT. See [LICENSE](LICENSE).

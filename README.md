# noshut

An open-source Claude Code starter kit that helps a network engineer build their own network-management co-pilot, inside their own git repository. You describe your environment in plain Markdown files, and Claude Code uses those files as the single source of truth when it helps you plan changes, review configs and write runbooks. The principle is **engine yes, data never**: this repo ships the engine (templates, roles, working rules), and your real network data never leaves your machine.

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

## Using it today

The current version is a set of Markdown templates. There is no guided setup yet (see [Roadmap](#roadmap--coming-in-v01)), so you fill the templates yourself, with Claude Code helping.

1. Make a private copy of the templates. The `knowledge/local/` folder is ignored by git, so whatever you put there stays on your machine:

   ```bash
   mkdir -p knowledge/local
   cp knowledge/network_env.md knowledge/cisco_inventory.md knowledge/tools_versions.md knowledge/constraints.md knowledge/runbooks.md knowledge/local/
   ```

2. In Claude Code, ask it to help you fill one file at a time, for example:

   ```
   Read knowledge/local/network_env.md and interview me to fill in the placeholders. Ask one section at a time.
   ```

3. Once the files are filled in, ask your questions against them:

   ```
   Using only the files in knowledge/local/, draft a change plan to add a new VLAN at SITE_A, with verification and rollback steps.
   ```

### The templates

| File | What it describes |
|---|---|
| `knowledge/network_env.md` | Sites, zones, segments and how the network is laid out |
| `knowledge/cisco_inventory.md` | Device classes: role, platform, OS version, licenses |
| `knowledge/tools_versions.md` | Your workstation, languages, automation tools and their versions |
| `knowledge/constraints.md` | Change management rules, maintenance windows, prohibited actions |
| `knowledge/runbooks.md` | Repeatable procedures in a fixed RB-xxx format |

The `knowledge/` folder also holds two early role prompt drafts (a coordinator and a network co-pilot). They will be replaced by a single `CLAUDE.md` role template in v0.1.

### Roles

- **Coordinator**: turns your requests into prioritized work and clear change briefs, and tells you which knowledge file is missing information.
- **Network co-pilot**: the technical side. Design reviews, change plans, troubleshooting playbooks and automation ideas, always constrained by your knowledge files.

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
- any file ending in `.local.md`, for example `network_env.local.md` or `CLAUDE.local.md` (ignored)

Before you push anything, check with `git status` that no real hostnames, IP addresses, site names or credentials are staged.

## Roadmap / coming in v0.1

- `CLAUDE.md` role template: coordinator and network co-pilot roles, zero-hallucination rules (unknowns marked `[UNVERIFIED]`), one change phase at a time with a check before the next.
- Guided `setup`: an interview that asks about your vendors, platforms, versions, tools and constraints, and writes your local knowledge files for you.
- Masking of sensitive names (sites, hosts, customers, VLAN names, IP addresses) before they reach the assistant.
- Generic runbooks written from scratch with documentation-only addresses.

## License

MIT. See [LICENSE](LICENSE).

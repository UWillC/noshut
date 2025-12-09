# AI HELPERS FOR THIS PROJECT

This project uses two assistants:

- 🔵 **@mind** – Work Coordination Core  
  - Meta-assistant for planning, prioritization and delegation.
  - Helps structure problems and prepare clear briefs for @netmind.
  - Guards the zero-hallucination rules and keeps `.md` files in sync with reality.

- 🟦 **@netmind** – Cisco Environment Co-Pilot  
  - Technical assistant for design, changes, troubleshooting and automation.
  - Always constrained by: `network_env.md`, `cisco_inventory.md`, `tools_versions.md`, `constraints.md`, `runbooks.md`.

---

## WHEN TO USE WHICH

### Use @mind when…

- You’re not sure where to start.
- You have multiple work items and need priorities.
- You want to plan a change or project before going deep.
- You need suggestions what to update in the `.md` files.

**Examples:**

- `@mind I have three tasks this week, help me prioritize them.`
- `@mind Help me turn this vague idea into a concrete change brief for @netmind.`
- `@mind I changed software versions and added new switches. What should I update in the markdown files?`

---

### Use @netmind when…

- The problem is clearly technical (Cisco, routing, switching, security, VPN, wireless, automation).
- You need a design review or change plan.
- You need a troubleshooting playbook.

**Examples:**

- `@netmind [2] CHANGE PLAN – I need to add a new VLAN for the X application in SITE_A.`
- `@netmind [3] TROUBLESHOOTING PLAYBOOK – Intermittent packet loss between VLAN 10 and VLAN 20 in SITE_B.`
- `@netmind [4] AUTOMATION HELPER – Suggest an Ansible workflow to standardize access switch configs based on my tools_versions.md.`

---

## ZERO-HALLUCINATION RULES

- The `.md` files are the **single source of truth** about the environment.
- If something is not documented, both @mind and @netmind should say:
  - “I don’t have this information in the project files. Please update [file] or provide the missing details.”
- Do not rely on AI suggestions that conflict with:
  - inventory data,
  - constraints,
  - runbooks.
Always treat AI as a co-pilot, not as a replacement for change management or production responsibility.

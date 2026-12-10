# RB-003: Management VLAN and SSH access on a switch (Cisco IOS / IOS XE)

| Field | Value |
|---|---|
| ID | RB-003 |
| Title | Management VLAN and SSH access on a switch |
| Platform | Cisco Catalyst access switches (Layer 2), IOS XE and IOS (classic), standalone or stack |
| Runbook version | 0.1 |
| Status | Draft, not lab-tested. Check every `[VERIFY]` item for your release. |
| Last reviewed | 2026-12-10 |

---

## 1. Purpose and scope

**Purpose.** Move remote management of a Layer 2 access switch to a dedicated management VLAN, reachable only over SSH version 2, only from the administrators' network, with a local emergency user. The new path is built next to the old one and tested from a second session before anything old is closed, so you never lose the way back to the switch.

**Applies to:**

- Catalyst access switches running IOS XE or classic IOS, standalone or stacked, that work at Layer 2 (no routing between VLANs on the switch).
- A switch that is managed today through telnet, through VLAN 1, or through an address you want to retire.
- A switch you reach either from the console (recommended) or remotely with a reload timer, as described in section 2.

**Does not apply to:**

- Designing the management network (addressing, routing in the core). This runbook takes the VLAN, address, gateway and administrators' network as given values.
- `aaa new-model`, TACACS+ or RADIUS. Turning on AAA changes login on every line, the console included, so it is a separate change with its own lockout risk: see RB-005 (planned). The local user created here is meant to become the fallback user in that runbook.
- Switches that route (`ip routing`) beyond a default route, management on a routed port, and custom VRFs on the SVI. The dedicated management port in `Mgmt-vrf` is covered only briefly, in Appendix A.
- User public-key login (`ip ssh pubkey-chain`), certificates, and full hardening (control-plane policing, login blocking, legal banners, HTTP server). Section 5 lists them as next steps.
- NTP, SNMP, syslog and configuration backup targets. They need to follow the new address (phase 5), but their configuration belongs to other runbooks (NTP: RB-004, planned).
- Routers, wireless controllers, Nexus (NX-OS) and non-Cisco platforms.

**Result.** The switch answers SSH version 2 on `192.0.2.21` in the management VLAN, accepts new sessions only from `198.51.100.0/24`, logs refused attempts, refuses telnet, and authenticates with a local user. After the soak period, the old management address is removed. The console line is never changed.

---

## 2. Prerequisites and risk

**Prerequisites:**

1. **Console access (recommended, the default in this runbook).** A physical console or a console server. This runbook never changes `line con 0`, so the console stays a way back whatever happens to SSH, the access list or the VLAN.
2. **Remote only, if there is no console: a reload timer.** Before every step that can cut your access (marked **cut risk** in the tables), schedule a reload with `reload in [MINUTES]` and do not save the configuration until the new path has been tested from a second session. If you lose access, the switch reloads when the timer expires and comes back with the saved (startup) configuration, the state before the step. The price: a reload stops every port on the switch (every member, on a stack), so this path needs a maintenance window. **Working remotely without a console and without a running timer is not allowed in this runbook.** Appendix B describes a configuration revert timer as an alternative without a reload `[VERIFY]`.
3. Change approval and a maintenance window, as your change rules require (`knowledge/local/constraints.md`).
4. **Values from your management design:** management VLAN ID and name, address and mask for the switch, default gateway, the administrators' network allowed to connect, the uplink that carries the VLAN to the core, and a name for the local emergency user. The examples use VLAN `[MGMT_VLAN]`, address `192.0.2.21/24`, gateway `192.0.2.1`, administrators' network `198.51.100.0/24`, uplink `[UPLINK_IF]` and user `[ADMIN_USER]`. The secret for the user is typed by hand when you configure it and never written into a file.
5. **The management VLAN already exists on the path to the gateway** (core and any switch in between allow it on their trunks), and the gateway `192.0.2.1` is configured. This runbook changes only the access switch.
6. **A list of everything that uses the old management address:** monitoring, syslog, configuration backups, SNMP managers, NTP, jump hosts, documentation. Phase 5 moves them before the old address goes away.
7. A configuration backup and a state baseline, both checked (phase 1). **This step is mandatory.**

**Impact.** On the console path, no user traffic stops: the steps add a VLAN to a trunk and change management access only. On the remote path, a reload timer that expires reloads the switch: plan for a full outage of the switch, or of the stack, during the window.

**Risks:**

| Risk | Effect | Mitigation |
|---|---|---|
| `switchport trunk allowed vlan [MGMT_VLAN]` typed without `add` | The allowed list on the uplink is replaced by one VLAN: every user VLAN stops and you are cut off | Always `add`; allowed list recorded in step 1.4; step under console or timer (step 2.3) |
| Management VLAN not carried by the next switch or the core | The SVI is `up/up` but the gateway does not answer | GATE 2: ping the gateway from the switch and the new address from an administrator host, before anything is closed |
| Default gateway changed to the new subnet | Sessions through the old address can stop, because a Layer 2 switch has one default gateway for all its addresses | Step under console or timer (step 2.5); continue from a new session to the new address |
| Access list on the vty lines without the network you work from | Every new SSH session is refused | Access list built and checked (`show access-lists`) before `access-class`; tested from a new session; console or timer |
| `transport input ssh` before SSH works | Telnet refused and SSH not working: no remote access | Order: key, SSH version 2 and a successful SSH login (GATE 3) before the vty lines change in phase 4 |
| `login local` without a local user | No new session can log in on the vty lines | User created and checked before `login local` (steps 3.5 and 3.6); step 3.6 under console or timer; first session stays open until GATE 3 |
| Answering `yes` to "System configuration has been modified. Save?" when scheduling `reload in` | A configuration you did not mean to keep is saved, and the timer can no longer restore the old state | Answer `no` (steps 2.1, 3.0 and 4.1); `write memory` only after `reload cancel` and a test from a second session |
| `access-class` or `transport input` on only part of the vty lines | Some sessions still accept telnet or skip the access list | `line vty 0 15` and the number of lines checked with `show line` (step 1.7) `[VERIFY]` |
| RSA key replaced or removed (`crypto key generate` over an existing key, `crypto key zeroize`) | Current SSH sessions can close; clients warn about a changed host key | Done only from the console or a telnet session; existing key of 2048 bits or more is kept (step 3.3) |
| Old address removed too early | Monitoring, syslog and backups lose the switch | Phase 5 only after the soak period and after every user of the old address has moved |

---

## 3. Procedure

Work through the phases in order. Each phase ends with a gate: check the listed output before you go on. If an output does not match, stop and use section 4. **Keep your first session (console, or the session you started with) open until the gate of the phase passes.** Existing sessions are not closed by an access list or by `transport input`, so a session that still works proves nothing: every test in this runbook uses a **new** session. The spare session can itself be closed by the vty idle timeout during a long phase: keep it active (for example `show clock` every few minutes) and check that it still answers before each cut-risk step.

### Phase 1: Pre-checks and configuration backup (mandatory)

The `show` commands in the first block can be pasted. **Type the `copy` command in the second block by hand.** It asks for the remote host, file name and password, and pasted lines would land as answers to those prompts.

```
show version
show running-config
show vtp status
show vlan brief
show interfaces trunk
show ip interface brief
show ip default-gateway
show ip route
show ip ssh
show crypto key mypubkey rsa
show running-config | section line vty
show line
show users
show access-lists
show reload
```

```
! swap [HOSTNAME], <your-user>, 192.0.2.10 before applying
! interactive: type one command at a time, do not paste
copy running-config scp://<your-user>@192.0.2.10/[HOSTNAME]-pre-mgmt.cfg
```

| Step | Command | Verification | Rollback |
|---|---|---|---|
| 1.1 | `show version` | Record model, release and, on a stack, the members. Note whether `algorithm-type scrypt` is likely available on this release `[VERIFY]` | n/a (read-only) |
| 1.2 | `show running-config` | Captured to your workstation | n/a (read-only) |
| 1.3 | `show vtp status`, `show vlan brief` | VTP mode recorded. In VTP client mode the switch cannot create VLANs: create `[MGMT_VLAN]` on the VTP server, or stop. In server mode, a VLAN created here appears on every switch in the VTP domain: go on only if your design wants that, otherwise stop. In transparent mode the VLAN stays local `[VERIFY]` for your VTP version. Record whether `[MGMT_VLAN]` exists already | n/a (read-only) |
| 1.4 | `show interfaces trunk`, `show running-config interface [UPLINK_IF]` | **The allowed VLAN list on `[UPLINK_IF]` written down exactly** (`[BASELINE_VLAN_LIST]`), copied from the `switchport trunk allowed vlan` lines of the running configuration: `show interfaces trunk` shows ranges and wraps long lists. No such line means all VLANs are allowed; write that down too. It is the only way to repair the trunk if the allowed list gets replaced. If the uplink is a port channel, `[UPLINK_IF]` is the `Port-channel` interface, not a member port | n/a (read-only) |
| 1.5 | `show ip interface brief`, `show ip default-gateway` or `show ip route` `[VERIFY]` | The current management path recorded: interface (`[OLD_MGMT_IF]`, often `Vlan1`), address (`[OLD_MGMT_IP]`) and default gateway (`[OLD_GATEWAY]`). Confirm that `ip routing` is off (`show running-config \| include ip routing` returns nothing): this runbook is for Layer 2 switches | n/a (read-only) |
| 1.6 | `show ip ssh`, `show crypto key mypubkey rsa` | Whether SSH is already on, its version, and whether an RSA key exists and its size | n/a (read-only) |
| 1.7 | `show running-config \| section line vty`, `show line` | Every vty line range listed (`0 4`, `5 15` or more) with its current `transport input`, `login` and `access-class` `[VERIFY]` the number of vty lines on your platform | n/a (read-only) |
| 1.8 | `show users`, `show access-lists`, `show reload` | Who else is connected (tell them before the window); existing access lists, so the new name `[MGMT_ACL]` is not already in use; no reload scheduled | n/a (read-only) |
| 1.9 | `copy running-config scp://<your-user>@192.0.2.10/[HOSTNAME]-pre-mgmt.cfg` | Copy reports bytes copied with no error; on the server the file opens and ends with `end` | n/a (no change on the switch) |
| 1.10 | Unsaved changes: compare `show running-config` with `show startup-config` | They match. If they do not, someone changed the switch without saving: find out why and save or discard **before** phase 2. A reload timer restores the startup configuration, so unsaved changes from before the window would be lost with it | n/a (read-only) |

Notes for phase 1:

- `copy` asks for the destination file name and the password interactively. Do not put a password in the URL.
- The running configuration contains secrets in hashed or reversible form. Store the backup as you store any other secret-bearing file.

> **GATE 1: before phase 2, confirm that the configuration backup exists on 192.0.2.10 (or your server) and ends with `end`, send back `show interfaces trunk` with the allowed VLAN list of `[UPLINK_IF]` written down, and state your access path: console, or remote with a reload timer.**

### Phase 2: Management VLAN, SVI and default gateway

**Remote only:** start this phase with the reload timer. **Type these commands by hand.** `reload in` asks two questions, and pasted lines would land as answers.

```
! swap [MINUTES] before applying
! destructive: type one command at a time, do not paste
reload in [MINUTES]
show reload
```

If `reload in` asks "System configuration has been modified. Save?", answer **`no`**. On a switch that passed step 1.10 the question should not appear; if it does, answer `no`, run `reload cancel` and check step 1.10 again. Then confirm the reload prompt: this only schedules the reload. Choose `[MINUTES]` long enough for the phase and its gate (for example 15).

The VLAN and SVI block can be pasted after you have swapped every placeholder. **Read the trunk line once more before you press Enter: it must say `add`.**

```
! swap [MGMT_VLAN], [MGMT_VLAN_NAME], [UPLINK_IF], 192.0.2.21 before applying
configure terminal
 vlan [MGMT_VLAN]
  name [MGMT_VLAN_NAME]
 exit
 interface [UPLINK_IF]
  switchport trunk allowed vlan add [MGMT_VLAN]
 exit
 interface Vlan[MGMT_VLAN]
  description Management
  ip address 192.0.2.21 255.255.255.0
  no shutdown
 end
```

The default gateway is a separate step. **Type it by hand.**

```
! swap 192.0.2.1 before applying
! destructive: type one command at a time, do not paste
configure terminal
 ip default-gateway 192.0.2.1
 end
```

| Step | Command | Verification | Rollback |
|---|---|---|---|
| 2.1 | Remote only: `reload in [MINUTES]` (answer `no` to "Save?", then confirm), `show reload` | `show reload` reports the scheduled reload and the time left | `reload cancel` |
| 2.2 | `vlan [MGMT_VLAN]` / `name [MGMT_VLAN_NAME]` | `show vlan brief` lists the VLAN as `active` | `no vlan [MGMT_VLAN]` (only if it did not exist in step 1.3) |
| 2.3 | **Cut risk.** `interface [UPLINK_IF]` / `switchport trunk allowed vlan add [MGMT_VLAN]` | `show interfaces trunk`: the allowed list on `[UPLINK_IF]` is `[BASELINE_VLAN_LIST]` plus `[MGMT_VLAN]`, nothing removed. The VLAN shows as allowed, active and forwarding on the uplink | `switchport trunk allowed vlan remove [MGMT_VLAN]`, only if `[MGMT_VLAN]` was not already allowed in the baseline (with "all VLANs" or a VLAN that was already there, `remove` would change user traffic: leave the line as it is). If the list was replaced: `switchport trunk allowed vlan [BASELINE_VLAN_LIST]` from the console (section 4) |
| 2.4 | `interface Vlan[MGMT_VLAN]` / `description Management` / `ip address 192.0.2.21 255.255.255.0` / `no shutdown` | `show ip interface brief \| include Vlan` lists `Vlan[MGMT_VLAN]` with `192.0.2.21`, `up` / `up`. `ping 192.0.2.1` from the switch succeeds (the gateway is in the same subnet, so this works before step 2.5) | `interface Vlan[MGMT_VLAN]` / `shutdown` / `no ip address`, then `no interface Vlan[MGMT_VLAN]` |
| 2.5 | **Cut risk.** `ip default-gateway 192.0.2.1` | `show ip default-gateway` `[VERIFY]` shows `192.0.2.1`. From an administrator host in `198.51.100.0/24`, `ping 192.0.2.21` succeeds. Record whether the old address `[OLD_MGMT_IP]` still answers: if it does not, continue from a new session to `192.0.2.21` | `ip default-gateway [OLD_GATEWAY]` |
| 2.6 | After GATE 2. Remote path: `reload cancel`, `show reload`, then `write memory` (type each one by hand). Console path: `write memory` | `show reload` reports no reload scheduled; `write memory` ends with `[OK]` | Before `write memory`: rollback column of each step. After it: section 4 |

Notes for phase 2:

- An SVI comes `up` only when the VLAN exists and at least one port in it is up and forwarding; here that is the uplink trunk. `up` / `down` means the VLAN is missing or not allowed on a working trunk.
- A Layer 2 switch has one default gateway for all of its addresses. If the old management address is in another subnet, its sessions depend on the old gateway, and step 2.5 can stop them. That is why step 2.5 is a cut-risk step.
- If the gateway does not answer, the VLAN is probably missing on the next switch or the core (prerequisite 5). Fix it there; do not change the uplink allowed list in any other way than `add`.
- If `ip routing` is on, `ip default-gateway` is ignored and the switch needs `ip route 0.0.0.0 0.0.0.0 192.0.2.1` instead `[VERIFY]`. Routing switches are out of scope for this runbook; stop and plan that change separately.

> **GATE 2: send back `show ip interface brief | include Vlan`, `show interfaces trunk`, the result of `ping 192.0.2.1` from the switch, and the result of `ping 192.0.2.21` from an administrator host in 198.51.100.0/24. The allowed list on the uplink must be the baseline plus `[MGMT_VLAN]`. Only then cancel the timer (remote path) and save (step 2.6).**

### Phase 3: SSH version 2 and the local user

Telnet and the old address keep working in this phase, but step 3.6 (`login local`) changes how every new vty session logs in, telnet included. It is a cut-risk step: **keep your first session open until GATE 3 passes**, and on the remote path run the whole phase under a reload timer.

**Remote only:** schedule the reload timer first, exactly as in step 2.1. The configuration was saved in step 2.6, so the "Save?" question should not appear; if it does, answer `no`.

```
! swap [MINUTES] before applying
! destructive: type one command at a time, do not paste
reload in [MINUTES]
show reload
```

```
! swap [HOSTNAME] before applying
configure terminal
 hostname [HOSTNAME]
 ip domain-name example.net
 end
show crypto key mypubkey rsa
```

Generate a key only if step 1.6 found none, or found one smaller than 2048 bits. **Type it by hand.** With an existing key, the switch asks whether to replace it, and replacing it can close the SSH sessions that use it `[VERIFY]`: do that only from the console or a telnet session, never from SSH.

```
! interactive: type one command at a time, do not paste
configure terminal
 crypto key generate rsa modulus 3072
 end
```

```
configure terminal
 ip ssh version 2
 ip ssh time-out 60
 ip ssh authentication-retries 3
 end
```

The user line contains a secret. **Type it by hand and never save it in a file.** Check the result before you change the vty login.

```
! swap [ADMIN_USER] before applying, type <your-secret> by hand
! interactive: type one command at a time, do not paste
configure terminal
 username [ADMIN_USER] privilege 15 algorithm-type scrypt secret <your-secret>
 end
show running-config | include username
```

Then the vty login. **Type it by hand**: it changes how every new session logs in.

```
! destructive: type one command at a time, do not paste
configure terminal
 line vty 0 15
  login local
 end
```

| Step | Command | Verification | Rollback |
|---|---|---|---|
| 3.0 | Remote only: `reload in [MINUTES]` (answer `no` to "Save?", then confirm), `show reload` | `show reload` reports the scheduled reload; the time left covers the phase and GATE 3 | `reload cancel` |
| 3.1 | `hostname [HOSTNAME]` (keep the current name if it is already right) | The prompt shows `[HOSTNAME]` | `hostname` with the old name |
| 3.2 | `ip domain-name example.net` (use your own domain) `[VERIFY]` some IOS XE releases write it as `ip domain name` | `show running-config \| include domain` shows the domain. A hostname and a domain name are needed before an RSA key can be generated | `no ip domain-name example.net` |
| 3.3 | `crypto key generate rsa modulus 3072` (only if needed, see above) | `show crypto key mypubkey rsa` shows a key with the new size. 2048 bits is the minimum; 3072 is the recommendation here `[VERIFY]` the largest size and the time it takes on your platform. ECDSA host keys (`crypto key generate ec keysize 256`) are an option on some releases `[VERIFY]` | A new key has no simple undo. If SSH misbehaves, log in from the console or telnet and generate it again |
| 3.4 | `ip ssh version 2` / `ip ssh time-out 60` / `ip ssh authentication-retries 3` | `show ip ssh` reports SSH enabled, version 2.0, timeout 60 and 3 retries | `no ip ssh version` (back to the default), `no ip ssh time-out`, `no ip ssh authentication-retries` |
| 3.5 | `username [ADMIN_USER] privilege 15 algorithm-type scrypt secret <your-secret>` `[VERIFY]` | `show running-config \| include username` shows `[ADMIN_USER]` with `secret 9` and a hash, never the secret in clear text. If the release has no `algorithm-type`, stop and check which hash types it supports: do not fall back to a clear-text or type 7 `password`. The hash does not prove that you typed the secret you meant: only the login in step 3.7 does, so the first session stays open until then | `no username [ADMIN_USER]` |
| 3.6 | **Cut risk.** `line vty 0 15` / `login local` | `show running-config \| section line vty` shows `login local` on every vty range from step 1.7. New sessions now ask for the local user. Your current session stays open | `line vty 0 15` / `login` (back to the old line login from step 1.7) |
| 3.7 | From an administrator host in `198.51.100.0/24`, open a **new** session: `ssh -l [ADMIN_USER] 192.0.2.21` | Login works, the prompt ends with `#` (privilege 15). Telnet still works at this point | Close the new session and check steps 3.3 to 3.6 |
| 3.8 | After GATE 3. Remote path: `reload cancel`, `show reload`, then `write memory` (type each one by hand). Console path: `write memory` | No reload scheduled; `write memory` ends with `[OK]` | Before `write memory`: rollback column of 3.1 to 3.6. After it: section 4 |

Notes for phase 3:

- `login local` (step 3.6) is part of this phase because SSH without AAA needs a local user on the vty lines. It also changes new telnet logins to the local user, which is why the user is checked first (step 3.5).
- The local user is the emergency account. When AAA comes in (RB-005, planned), it is the fallback when the servers cannot be reached. Keep its secret in your password manager, not in a file in this repository.
- `enable secret`: with `privilege 15` the user lands in privileged mode, so this runbook does not need one. If the configuration has an `enable password` line (clear text or type 7), plan its replacement with an `enable algorithm-type scrypt secret` `[VERIFY]` as a separate change.
- `service password-encryption` turns clear-text passwords into type 7, which is reversible obfuscation, not encryption. It does not protect a `password` line; a `secret` line with type 9 does.

> **GATE 3: send back `show ip ssh` (SSH enabled, version 2.0) and `show running-config | section line vty`, and confirm that a new SSH session as `[ADMIN_USER]` to 192.0.2.21 from 198.51.100.0/24 logs in. The first session or the console is still open. Only then cancel the timer (remote path) and save (step 3.8).**

### Phase 4: Restrict the vty lines: access list, SSH only, telnet off

**Run this phase from a new SSH session to `192.0.2.21`, with the console or your first session kept open as a spare.** It closes telnet and limits who can open new sessions.

**Remote only:** schedule the reload timer first, exactly as in step 2.1 (answer `no` to "Save?").

```
! swap [MINUTES] before applying
! destructive: type one command at a time, do not paste
reload in [MINUTES]
show reload
```

Build the access list and check it before it is applied.

```
! swap [MGMT_ACL], 198.51.100.0 before applying
configure terminal
 ip access-list standard [MGMT_ACL]
  permit 198.51.100.0 0.0.0.255
  deny any log
 end
show access-lists [MGMT_ACL]
```

Then the vty lines. **Type these commands by hand**: each of them can cut new sessions.

```
! swap [MGMT_ACL] before applying
! destructive: type one command at a time, do not paste
configure terminal
 line vty 0 15
  access-class [MGMT_ACL] in
  transport input ssh
  exec-timeout 10 0
 end
show running-config | section line vty
```

| Step | Command | Verification | Rollback |
|---|---|---|---|
| 4.1 | Remote only: `reload in [MINUTES]` (answer `no` to "Save?", then confirm), `show reload` | The reload is scheduled; time left covers the phase and GATE 4 | `reload cancel` |
| 4.2 | `ip access-list standard [MGMT_ACL]` / `permit 198.51.100.0 0.0.0.255` / `deny any log` | `show access-lists [MGMT_ACL]` lists exactly the entries you typed, with `deny any log` last. The network you work from is inside the permit. Keep the permit as narrow as your administrators' network: one subnet, not a summary of the whole company. If a tool from prerequisite 6 logs in to the switch itself (for example a backup server at 192.0.2.10 that pulls the configuration over SSH, or a monitoring host), add `permit host` for it before `deny any log`, and move any tool that still uses telnet to SSH before this phase | `no ip access-list standard [MGMT_ACL]` |
| 4.3 | **Cut risk.** `line vty 0 15` / `access-class [MGMT_ACL] in` | `show running-config \| section line vty` shows the `access-class` on every vty range | `line vty 0 15` / `no access-class [MGMT_ACL] in` (on the Appendix A path: `no access-class [MGMT_ACL] in vrf-also`) |
| 4.4 | **Cut risk.** `transport input ssh` | Same output shows `transport input ssh` on every vty range | `line vty 0 15` / `transport input` with the value recorded in step 1.7 |
| 4.5 | `exec-timeout 10 0` | Same output shows the timeout | `exec-timeout` with the old value, or `no exec-timeout` |
| 4.6 | From an administrator host in `198.51.100.0/24`, open a **new** session: `ssh -l [ADMIN_USER] 192.0.2.21` | Login works. `show access-lists [MGMT_ACL]` shows the permit counter going up | Rollback column of 4.3 and 4.4 from your spare session or the console |
| 4.7 | From the same host: `telnet 192.0.2.21` | The connection is refused or closed without a login prompt | n/a (test only) |
| 4.8 | If you have a host outside the permit, for example `203.0.113.50`: `ssh 192.0.2.21` from it | The session is refused; the `deny any log` counter goes up and the switch logs the refused attempt | n/a (test only) |
| 4.9 | After GATE 4. Remote path: `reload cancel`, `show reload`, then `write memory` (type each one by hand). Console path: `write memory` | No reload scheduled; `write memory` ends with `[OK]` | Before `write memory`: rollback column of 4.2 to 4.5. After it: section 4 |

Notes for phase 4:

- `access-class` and `transport input` act on new sessions. Your current session stays open even if it would now be refused, so only the new session in step 4.6 tells you the change works.
- The vty access list only filters sessions to the switch. Copies the switch starts itself, such as `copy running-config scp://...` to 192.0.2.10, are outgoing connections and are not affected.
- Telnet sends the login and everything after it in clear text. After this phase, the only remote way in is SSH from the administrators' network.
- The old address `[OLD_MGMT_IP]` still accepts SSH from the permitted network until phase 5, because the access list is on the vty lines, not on an interface.
- The `password` line under `line vty`, if any, is no longer used once `login local` is set. Remove it as a separate cleanup after the soak period.

> **GATE 4: send back `show running-config | section line vty` and `show access-lists [MGMT_ACL]`, with the results of steps 4.6 (SSH works from 198.51.100.0/24), 4.7 (telnet refused) and, if you ran it, 4.8 (SSH from outside refused, deny counter up). Only then cancel the timer (remote path) and save (step 4.9).**

### Phase 5: Retire the old management path (after the soak period)

Wait for the soak period your change rules set (for example one business day), and move every user of the old address first: monitoring, syslog, configuration backups, SNMP managers, NTP, jump hosts and documentation (prerequisite 6). **Run this phase from an SSH session to `192.0.2.21` or from the console, never through the old address.** Type the commands by hand: they remove an address someone may still be using.

```
! swap [OLD_MGMT_IF] before applying
! destructive: type one command at a time, do not paste
configure terminal
 interface [OLD_MGMT_IF]
  no ip address
  shutdown
 end
show ip interface brief
```

| Step | Command | Verification | Rollback |
|---|---|---|---|
| 5.1 | Every user of `[OLD_MGMT_IP]` moved to `192.0.2.21` | Your monitoring shows the switch as reachable on `192.0.2.21`; the latest configuration backup and syslog messages arrived from the new address | n/a (outside the switch) |
| 5.2 | `interface [OLD_MGMT_IF]` / `no ip address` / `shutdown` (for example `Vlan1`) | `show ip interface brief` shows `[OLD_MGMT_IF]` unassigned and administratively down; `192.0.2.21` still answers | `interface [OLD_MGMT_IF]` / `ip address` with the old address and mask from the phase 1 backup / `no shutdown` |
| 5.3 | `write memory` | Ends with `[OK]` | As 5.2, then `write memory` |

> **GATE 5: send back `show ip interface brief` and a confirmation from your monitoring and syslog that the switch is visible on 192.0.2.21. The change is closed when the old address is gone and nothing missed it.**

---

## 4. Rollback

| Where you are | What to do |
|---|---|
| Phase 1 | Nothing changed on the switch. |
| Phase 2 to 4, session alive, configuration not saved yet | Undo the steps with the rollback column of each table, newest step first. On the remote path, `reload cancel` only after the switch is back to the phase 1 state, so the timer protects you while you undo. |
| Phase 2 to 4, cut off, reload timer running | Wait for the timer. The switch reloads with the startup configuration, which is the state before the phase. Nobody answers `yes` to a save question in the meantime. Then repeat phase 1 checks before you try again. |
| Cut off, no timer, console available | From the console: `line vty 0 15` / `no access-class [MGMT_ACL] in` (or `no access-class [MGMT_ACL] in vrf-also` on the Appendix A path) / `transport input ssh telnet` (temporary, only to get back in), and `ip default-gateway [OLD_GATEWAY]` if step 2.5 cut the old path. Then find the cause before you try again. |
| Cut off, no timer, no console | No remote way back: someone has to go to the switch. This is the case the runbook forbids (section 2, prerequisite 2). |
| Trunk allowed list replaced (step 2.3 typed without `add`) | From the console: `interface [UPLINK_IF]` / `switchport trunk allowed vlan [BASELINE_VLAN_LIST]`, with the full list from step 1.4, then `switchport trunk allowed vlan add [MGMT_VLAN]`. Check `show interfaces trunk` against the baseline. |
| After `write memory` in phase 2, 3 or 4 | Undo the lines by hand against the phase 1 backup, step by step from the rollback columns. Avoid copying the whole backup into `running-config`: it merges rather than replaces, and leaves the new lines in place. Save again when the configuration matches the backup. |
| Phase 5 | `interface [OLD_MGMT_IF]` / `ip address` with the old address and mask / `no shutdown`, then `write memory`. |

After any rollback, run the phase 1 checks again and record why the change was rolled back.

---

## 5. Notes

**New path next to the old one.** The order of this runbook is the protection: build the VLAN and SVI (phase 2), make SSH work (phase 3), and only then restrict the vty lines (phase 4) and remove the old address (phase 5). Every closing step comes after a test from a new session through the new path.

**The reload timer.** `reload in [MINUTES]` schedules a reload; `show reload` shows the time left; `reload cancel` stops it. When the timer expires, the switch reloads with the startup configuration, so it only helps while the change is not saved. Save only after `reload cancel`. On a stack, the reload restarts every member.

**Console line untouched.** No step changes `line con 0`. The console remains a way in with its current login, whatever happens to the vty lines.

**SSH algorithms.** Newer releases let you limit the SSH ciphers, key exchange and MAC algorithms (`ip ssh server algorithm ...`) `[VERIFY]` the keywords on your release. Do it as a separate change and test it with every SSH client your team uses.

**IPv6.** The same SVI can carry an IPv6 management address, for example from `2001:db8:0:10::/64`. If you add one, the vty lines need an IPv6 access list as well (`ipv6 access-class`) `[VERIFY]`, or IPv6 sessions bypass the IPv4 list.

**Next steps after this runbook:** central AAA with the local user as fallback (RB-005, planned), NTP (RB-004, planned), `no ip http server` and `no ip http secure-server` if the web interface is not used, a login banner as your policy requires, and the cleanup of the unused vty `password` line.

**`[VERIFY]` items in this runbook:**

1. `crypto key generate ec keysize 256` and ECDSA host keys for SSH on your release.
2. The largest RSA modulus supported (3072, 4096) and how long generating it takes on your platform.
3. `algorithm-type scrypt` for `username` and `enable` on your release; older classic IOS releases may not have it.
4. The number of vty lines on your platform (`show line`) and whether `line vty 0 15` covers all of them.
5. `show ip default-gateway` on your release, and the default route needed instead of `ip default-gateway` when `ip routing` is on.
6. `access-class [MGMT_ACL] in vrf-also` for sessions that arrive in `Mgmt-vrf` (Appendix A).
7. The name `Mgmt-vrf` and the management port name (for example `GigabitEthernet0/0`) on your Catalyst model (Appendix A).
8. The prompts of `reload in` on your release (the save question, the confirmation), what `show reload` reports, and that an expiring timer reloads without asking to save.
9. `archive`, `configure terminal revert timer`, `configure confirm` and `configure revert now` on your release (Appendix B).
10. `ip ssh server algorithm` keywords on your release.
11. `ip domain-name` or `ip domain name` on your release.
12. Whether replacing the RSA key closes SSH sessions that are open.
13. Creating VLANs in each VTP mode and VTP version on your switches.
14. `ipv6 access-class` on the vty lines, if you add IPv6 management.

**Check items 4, 8 and 9 in a lab before the change window, not during it.** They are the protection against being cut off: when something goes wrong in the window, nobody reads release notes. This runbook stays a Draft until they are tested on hardware.

---

## Appendix A: Dedicated management port in Mgmt-vrf (IOS XE) `[VERIFY]`

Many Catalyst IOS XE switches have an out-of-band Ethernet management port (for example `GigabitEthernet0/0`) that sits in its own VRF, `Mgmt-vrf`, and does not switch user traffic `[VERIFY]` the port and VRF name on your model with `show ip interface brief` and `show vrf`. If you have a separate out-of-band network, you can use this port **instead of** phase 2. Phases 1, 3, 4 and 5 stay the same, with these differences:

```
! swap 192.0.2.21, 192.0.2.1 before applying
! destructive: type one command at a time, do not paste
configure terminal
 interface GigabitEthernet0/0
  vrf forwarding Mgmt-vrf
  ip address 192.0.2.21 255.255.255.0
  no shutdown
 exit
 ip route vrf Mgmt-vrf 0.0.0.0 0.0.0.0 192.0.2.1
 end
```

| Step | Command | Verification | Rollback |
|---|---|---|---|
| A.1 | `show vrf`, `show running-config interface GigabitEthernet0/0` | The port is already in `Mgmt-vrf`. If it is not, `vrf forwarding` removes any address it has: check before you type it | n/a (read-only) |
| A.2 | Address and `no shutdown` on the port | `show ip interface brief` shows the port `up` / `up` with `192.0.2.21`; `ping vrf Mgmt-vrf 192.0.2.1` succeeds | `interface GigabitEthernet0/0` / `no ip address` / `shutdown` |
| A.3 | `ip route vrf Mgmt-vrf 0.0.0.0 0.0.0.0 192.0.2.1` | `show ip route vrf Mgmt-vrf` lists the default route | `no ip route vrf Mgmt-vrf 0.0.0.0 0.0.0.0 192.0.2.1` |
| A.4 | In phase 4, step 4.3 (after the access list exists and after GATE 3): `line vty 0 15` / `access-class [MGMT_ACL] in vrf-also` instead of `access-class [MGMT_ACL] in` | Without `vrf-also`, sessions that arrive in a VRF can be refused `[VERIFY]`; test with a new SSH session as in step 4.6 | `line vty 0 15` / `no access-class [MGMT_ACL] in vrf-also` |

Notes for Appendix A:

- Phase 2 does not apply: no management VLAN, no trunk change and no `ip default-gateway` on this path.
- Copies and other services from the switch must name the VRF or the source interface, for example `copy running-config scp://<your-user>@192.0.2.10/[HOSTNAME]-pre-mgmt.cfg vrf Mgmt-vrf` `[VERIFY]` the syntax for each service on your release.
- The management port is not a console. Keep the console path from section 2 for the vty changes.

---

## Appendix B: Configuration revert timer instead of a reload timer `[VERIFY]`

On releases that support the configuration archive, a revert timer rolls the running configuration back on its own if you do not confirm the change in time. Unlike `reload in`, it does not restart the switch, so user traffic keeps flowing. Test it in a lab first: the rollback works by replacing the configuration, and on some releases some changes are not undone this way (for example crypto keys, or VLANs stored outside the configuration) `[VERIFY]`.

```
! interactive: type one command at a time, do not paste
configure terminal
 archive
  path flash:archive-config
 end
configure terminal revert timer [MINUTES]
```

Make the changes of the phase in that configuration session, end it, and run the gate tests from a new session. Then:

```
! interactive: type one command at a time, do not paste
configure confirm
```

| Step | Command | Verification | Rollback |
|---|---|---|---|
| B.1 | `archive` / `path flash:archive-config` (once) | `show archive` lists the archive path | `no archive` |
| B.2 | `configure terminal revert timer [MINUTES]`, then the changes of the phase | `show archive config rollback timer` `[VERIFY]` shows the time left | Let the timer expire, or `configure revert now` `[VERIFY]` |
| B.3 | After the gate passes: `configure confirm` | The timer is gone from `show archive config rollback timer`. Then `write memory` | As for a saved change (section 4) |

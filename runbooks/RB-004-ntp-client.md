# RB-004: Authenticated NTP client on a switch (Cisco IOS / IOS XE)

| Field | Value |
|---|---|
| ID | RB-004 |
| Title | Authenticated NTP client on a switch |
| Platform | Cisco Catalyst access switches (Layer 2), IOS XE and IOS (classic), standalone or stack |
| Runbook version | 0.1 |
| Status | Draft, not lab-tested. Check every `[VERIFY]` item for your release. |
| Last reviewed | 2026-12-10 |

---

## 1. Purpose and scope

**Purpose.** Make a Layer 2 access switch take its time only from your own NTP servers, with authentication, sourced from the management VLAN, and refuse NTP from anyone else. Logs from many devices then line up to the second. The clock is measured before anything changes, so the switch never jumps in time at a moment nobody planned.

**Applies to:**

- Catalyst access switches running IOS XE or classic IOS, standalone or stacked, at Layer 2, with one management interface (for example the management VLAN from RB-003).
- A switch with no NTP yet, or with NTP servers configured without authentication that you want to replace.
- NTP servers you run or trust, which support symmetric key authentication with the same key ID, algorithm and secret on both sides.

**Does not apply to:**

- Building NTP servers or a stratum design. This runbook takes the server addresses, the key ID and the algorithm as given values.
- The switch as a time source for others (`ntp master`, serving clients), symmetric peers, broadcast or multicast NTP, Autokey, NTS and PTP.
- Interface access lists, control-plane policing and firewalls on the path. They must let UDP port 123 through between the switch and the servers; this runbook only checks the result.
- Syslog, SNMP and AAA targets. AAA is RB-005 (planned).
- Routers, wireless controllers, Nexus (NX-OS) and non-Cisco platforms.

**Result.** The switch is synchronized to one of three NTP servers (`192.0.2.11`, `192.0.2.12`, `192.0.2.13`) over authenticated NTP, sends NTP from `Vlan[MGMT_VLAN]`, accepts NTP packets only from those three servers, and stamps every log message with date, time in milliseconds and time zone. Old servers without a key are removed after the soak period. No step changes the vty lines, the console line or the management access list.

---

## 2. Prerequisites and risk

**Prerequisites:**

1. **Console access (recommended).** No step in this runbook changes how you log in, so a remote SSH session is allowed, **with one exception**: if phase 1 finds a `time-range` that controls access to the switch (an entry in the vty access list or in an access list on the management interface), the steps that change the clock or the time zone (2.2, 2.3 and **the whole of phase 3** (3.2 to 3.5; the first synchronization happens in 3.4)) run only from the console. A clock change can open or close that entry at once.
2. **No reload timer.** This runbook does not use `reload in`. A reload does not undo a clock change: after a reload the switch takes its time from the hardware calendar, or from a default date on switches without one, which is worse than the state you started from. The protection here is the order of the steps and the console, not a timer.
3. **Three NTP servers** reachable from the management VLAN, each configured with key ID `1`, the same algorithm and the same secret. Three, because with two servers that disagree the switch cannot tell which one is wrong. Four is better if you have them.
4. **A reference clock** to measure the offset: a workstation that is synchronized to the same servers and shows the time in UTC.
5. Change approval and a maintenance window, as your change rules require (`knowledge/local/constraints.md`). NTP does not stop user traffic, but a planned clock change does affect logs, scheduled jobs and time-based rules.
6. **Values from your design:** server addresses, key ID and algorithm, management interface (`Vlan[MGMT_VLAN]`), a new access list name `[NTP_ACL]`, the largest offset you accept without setting the clock by hand (`[MAX_OFFSET]`, for example 60 seconds), and the time base: UTC (recommended) or local time with a time zone. The secret is typed by hand and never written into a file.
7. A configuration backup and a state baseline, both checked (phase 1). **This step is mandatory.**

**Impact.** No port stops and no session is closed. The clock can change once, in a planned step (2.3), or by up to `[MAX_OFFSET]` when NTP first synchronizes. Log timestamps change format after step 2.1.

**Risks:**

| Risk | Effect | Mitigation |
|---|---|---|
| An existing access list (for example the vty list from RB-003) edited for NTP instead of a new one | New SSH sessions are refused | A new list `[NTP_ACL]`, its name checked as unused in step 1.8; no step edits another list |
| Clock or time zone change while a `time-range` controls access to the switch | Management access opens or closes at the moment of the change | Inventory in step 1.6; steps 2.2, 2.3 and **the whole of phase 3** (3.2 to 3.5; the first synchronization happens in 3.4) from the console in that case (prerequisite 1) |
| Clock change and scheduled actions (`reload at`, `kron`, EEM timers) | A scheduled reload or job fires early, late or twice | Inventory in step 1.6; reschedule or cancel them before step 2.3, check them again in GATE 3 |
| Clock change and certificates | A certificate that looked valid becomes "not yet valid" or "expired", for example for HTTPS or a trustpoint | Inventory in step 1.6; check validity dates against the corrected time before step 2.3 |
| Large offset left to NTP | The first synchronization steps the clock by an unknown amount at an unknown moment, or NTP refuses to synchronize `[VERIFY]` | Offset measured in step 1.3; above `[MAX_OFFSET]`, one planned `clock set` in step 2.3 |
| `ntp authenticate` with a wrong key, algorithm or key ID | The switch does not synchronize. The clock keeps running on its own and drifts slowly, it does not jump | GATE 3 checks synchronization and authentication; rollback of 3.1 to 3.4 restores the old state |
| `ntp access-group peer` without one of the servers | That server is ignored; without all of them the switch stops synchronizing | List checked before it is applied (step 4.1); GATE 4 only after several poll intervals |
| Only one or two servers | A wrong server cannot be outvoted | Three servers (prerequisite 3) |
| `ntp master` already on the switch | The switch serves its own clock as a time source | Found in step 1.4; stop and plan its removal as a separate change |
| NTP key in the configuration backup | The key can be stored in clear text or in reversible type 7 form `[VERIFY]`; `service password-encryption` does not protect it (type 7 is reversible) | Store the backup as any other secret-bearing file; type the key by hand, never from a file |

---

## 3. Procedure

Work through the phases in order. Each phase ends with a gate: check the listed output before you go on. If an output does not match, stop and use section 4. NTP changes slowly: a server needs several poll intervals (64 seconds or more each) before the switch selects it, so plan at least 15 minutes for each of phases 3 and 4.

### Phase 1: Pre-checks, clock offset, time-dependent features and backup (mandatory)

The `show` commands in the first block can be pasted. **Type the `copy` command in the second block by hand.** It asks for the remote host, file name and password, and pasted lines would land as answers to those prompts.

```
show version
show clock detail
show calendar
show ntp status
show ntp associations
show running-config | include ntp|clock|timestamps
show time-range
show reload
show kron schedule
show event manager policy registered
show crypto pki certificates
show access-lists
show running-config | section line vty
show ip interface brief
ping 192.0.2.11
ping 192.0.2.12
ping 192.0.2.13
```

```
! swap [HOSTNAME], <your-user>, 192.0.2.10 before applying
! interactive: type one command at a time, do not paste
copy running-config scp://<your-user>@192.0.2.10/[HOSTNAME]-pre-ntp.cfg
```

| Step | Command | Verification | Rollback |
|---|---|---|---|
| 1.1 | `show version` | Record model, release and, on a stack, the members. Note which NTP authentication algorithms the release is likely to support `[VERIFY]` | n/a (read-only) |
| 1.2 | `show clock detail`, `show calendar` `[VERIFY]` | Record the time, the time source and whether the time is authoritative (a `*` before the time means it is not) `[VERIFY]`. Record whether the switch has a hardware calendar | n/a (read-only) |
| 1.3 | Compare `show clock detail` with your reference clock (prerequisite 4) | **Offset written down** in seconds, with its sign. Above `[MAX_OFFSET]`: step 2.3 is needed. If the time zone is not UTC, compare in the same zone. If the switch is synchronized (step 1.4) and the offset is still above `[MAX_OFFSET]`, the old server and your reference disagree: stop and find out which one is wrong before step 2.3 | n/a (read-only) |
| 1.4 | `show ntp status`, `show ntp associations`, `show running-config \| include ntp\|clock\|timestamps` | Current NTP state recorded: servers (`[OLD_NTP_SERVER]` for each one without a key), key IDs and algorithms (not the key strings), `ntp source`, `ntp access-group`, time zone, summer time and timestamp lines. **If `ntp master` is present, stop:** this runbook is for NTP clients. If key ID `1` is already in use, use a free key ID everywhere in this runbook, or stop and plan the key change | n/a (read-only) |
| 1.5 | `ping 192.0.2.11`, `ping 192.0.2.12`, `ping 192.0.2.13` | Each server answers from the switch. A ping does not prove that UDP 123 passes, GATE 3 does | n/a (read-only) |
| 1.6 | `show time-range`, `show reload`, `show kron schedule` `[VERIFY]`, `show event manager policy registered` `[VERIFY]`, `show crypto pki certificates` | **Time-dependent features listed:** every `time-range` and the access lists that use it (`show access-lists`), any `reload at`, scheduled jobs and timers, certificates with their validity dates. Mark each one that controls access to the switch (prerequisite 1) | n/a (read-only) |
| 1.7 | `show running-config \| section line vty`, `show ip interface brief` | Record the vty access list (do not change it) and the management interface `Vlan[MGMT_VLAN]` with its address, for example `192.0.2.21` | n/a (read-only) |
| 1.8 | `show access-lists` | The new name `[NTP_ACL]` is not in use | n/a (read-only) |
| 1.9 | `copy running-config scp://<your-user>@192.0.2.10/[HOSTNAME]-pre-ntp.cfg` | Copy reports bytes copied with no error; on the server the file opens and ends with `end` | n/a (no change on the switch) |

Notes for phase 1:

- `copy` asks for the destination file name and the password interactively. Do not put a password in the URL.
- Some `show` commands above do not exist on every release `[VERIFY]`. A command that is not recognized means the feature is not configured that way; note it and go on.

> **GATE 1: before phase 2, confirm that the configuration backup exists on 192.0.2.10 (or your server) and ends with `end`, send back `show clock detail`, the offset from step 1.3, `show ntp associations`, and the list of time-dependent features from step 1.6 with the ones that control access to the switch marked. State your access path: console, or remote SSH (allowed only if no `time-range` controls access).**

### Phase 2: Clock baseline: timestamps, time zone and one planned clock set

This phase prepares the clock so that NTP only has to make a small correction. Step 2.2 is optional (local time instead of UTC). Step 2.3 is needed only when the offset from step 1.3 is above `[MAX_OFFSET]`.

Log timestamps can be pasted.

```
configure terminal
 service timestamps log datetime msec localtime show-timezone
 service timestamps debug datetime msec localtime show-timezone
 end
```

**Optional, only if you keep local time on your devices.** The time zone moves the displayed time, and every `time-range` is evaluated in local time. **Type it by hand.**

```
! swap [TZ_NAME], [UTC_OFFSET_HOURS], [UTC_OFFSET_MINUTES], [DST_NAME] before applying
! type by hand: the displayed time changes when you press Enter
configure terminal
 clock timezone [TZ_NAME] [UTC_OFFSET_HOURS] [UTC_OFFSET_MINUTES]
 clock summer-time [DST_NAME] recurring
 end
show clock detail
```

**Only if the offset is above `[MAX_OFFSET]`.** Before you type it, reschedule or cancel the scheduled actions from step 1.6 and check the certificates against the corrected date. Read the time from your reference clock in the time zone the switch uses, and **type it by hand.**

```
! swap [HH:MM:SS], [DAY], [MONTH], [YEAR] before applying
! type by hand: read the time from the reference clock just before you press Enter
clock set [HH:MM:SS] [DAY] [MONTH] [YEAR]
show clock detail
```

| Step | Command | Verification | Rollback |
|---|---|---|---|
| 2.1 | `service timestamps log datetime msec localtime show-timezone`, the same for `debug` | `show running-config \| include timestamps` shows both lines. A new log message (for example from entering and leaving configuration mode) shows date, milliseconds and time zone | The timestamp lines recorded in step 1.4 |
| 2.2 | Optional: `clock timezone [TZ_NAME] [UTC_OFFSET_HOURS] [UTC_OFFSET_MINUTES]`, `clock summer-time [DST_NAME] recurring` `[VERIFY]` the rule. From the console if a `time-range` controls access | `show clock detail` shows the zone name and a time that matches the reference clock in that zone | `no clock summer-time`, `no clock timezone` (back to UTC), or the lines from step 1.4 |
| 2.3 | Only if the offset is above `[MAX_OFFSET]`: `clock set [HH:MM:SS] [DAY] [MONTH] [YEAR]`. From the console if a `time-range` controls access | `show clock detail` is within a few seconds of the reference clock. `show reload` shows no unexpected reload. On switches with a calendar, `show calendar` may still show the old time until step 5.3 `[VERIFY]` | A clock change has no undo. If the time is wrong, set it again from the reference clock |
| 2.4 | After GATE 2: `write memory` | Ends with `[OK]` | Before `write memory`: rollback column of 2.1 and 2.2. After it: section 4 |

Notes for phase 2:

- **UTC is the recommended time base.** Logs from devices in different zones then compare without conversion, and there is no hour that happens twice in autumn. With UTC, skip step 2.2; the keyword `localtime` in step 2.1 then shows UTC.
- `clock summer-time [DST_NAME] recurring` with no further values applies the United States rule on many releases `[VERIFY]`. Elsewhere, give the rule explicitly: `recurring [START_WEEK] [START_DAY] [START_MONTH] [START_HH:MM] [END_WEEK] [END_DAY] [END_MONTH] [END_HH:MM]`, in local time.
- `clock set` is typed in privileged mode, not in configuration mode, and uses the time zone already configured.
- Do not set the clock to "close enough" by memory. One planned change to the right time is the goal; a second change later is another jump.

> **GATE 2: send back `show clock detail` with the offset to your reference clock (it must now be below [MAX_OFFSET]), `show running-config | include clock|timestamps`, and confirm that the scheduled actions and certificates from step 1.6 are still as intended. Then save (step 2.4).**

### Phase 3: Authentication, source interface and servers

Authentication goes on **before** the new servers are added, so the switch never takes time from them without checking the key. Servers configured without a key (`[OLD_NTP_SERVER]`) stop counting as soon as `ntp authenticate` is on `[VERIFY]`; they are removed in phase 5. The clock keeps running in the meantime, it does not jump.

The key line contains a secret. **Type it by hand and never save it in a file.** Use the algorithm your servers use; `hmac-sha2-256` where both sides support it `[VERIFY]`, `md5` only if the servers or the release support nothing else.

```
! type <your-secret> by hand
! interactive: type one command at a time, do not paste
configure terminal
 ntp authentication-key 1 hmac-sha2-256 <your-secret>
 ntp trusted-key 1
 ntp authenticate
 end
show running-config | include ntp
```

The source interface and the servers can be pasted after you have swapped every placeholder.

```
! swap [MGMT_VLAN], 192.0.2.11, 192.0.2.12, 192.0.2.13 before applying
configure terminal
 ntp source Vlan[MGMT_VLAN]
 ntp server 192.0.2.11 key 1 prefer
 ntp server 192.0.2.12 key 1
 ntp server 192.0.2.13 key 1
 end
show ntp associations
```

| Step | Command | Verification | Rollback |
|---|---|---|---|
| 3.1 | `ntp authentication-key 1 hmac-sha2-256 <your-secret>` (or `md5`) `[VERIFY]` the keyword | `show running-config \| include ntp` shows key `1` with the algorithm. The secret is not readable in clear text, or is shown in a form you treat as secret `[VERIFY]` | `no ntp authentication-key 1` |
| 3.2 | `ntp trusted-key 1`, `ntp authenticate` | Both lines in the running configuration. `show ntp associations detail`: servers without a key are no longer selected `[VERIFY]` | `no ntp trusted-key 1`, `no ntp authenticate` (the switch then takes time again from servers without a key, see section 4) |
| 3.3 | `ntp source Vlan[MGMT_VLAN]` | `show running-config \| include ntp source` shows the interface | `no ntp source` |
| 3.4 | `ntp server 192.0.2.11 key 1 prefer`, `ntp server 192.0.2.12 key 1`, `ntp server 192.0.2.13 key 1`. From the console if a `time-range` controls access: the first synchronization can change the clock by up to `[MAX_OFFSET]` | Wait at least 10 minutes. `show ntp associations` lists the three servers; one is marked `*` (the server the clock follows), the others `+` (candidates) or `#` (selected); `reach` is above 0 and rising towards `377`. `show ntp status`: "Clock is synchronized", a stratum one higher than the selected server, reference `192.0.2.11` or another of the three | `no ntp server 192.0.2.11`, `no ntp server 192.0.2.12`, `no ntp server 192.0.2.13` |
| 3.5 | `show ntp associations detail` | For each of the three servers the entry reads "authenticated" (or the release's equivalent) `[VERIFY]` the wording | n/a (read-only) |
| 3.6 | After GATE 3: `write memory` | Ends with `[OK]` | Before `write memory`: rollback column of 3.1 to 3.4. After it: section 4 |

Notes for phase 3:

- A server that never reaches `*`, `+` or `#` and stays with `reach 0` is not answering: check UDP 123 on the path, the server address and `ntp source`. A server with `reach` above 0 that is never selected and is not authenticated usually has a different key, key ID or algorithm than the switch.
- `x` in `show ntp associations` marks a server that disagrees with the others (a falseticker). With three servers the switch can still follow the two that agree; tell the owners of the third.
- `ntp source` makes the switch send NTP from the management address. Servers or firewalls that only accept known clients then see `192.0.2.21` (or your address), not another interface.
- On a stack, the active switch runs NTP for all members `[VERIFY]`.
- Never send back or paste the `ntp authentication-key` line, in any form. If it reached a chat, a ticket or a log, treat the key as exposed and rotate it on the servers and every client.

> **GATE 3: send back `show ntp status` (synchronized), `show ntp associations` (one server with `*`, `reach` above 0 for all three) and the lines of `show ntp associations detail` that show authentication for each server, and `show clock detail` (time source NTP, offset to your reference clock below one second). Then save (step 3.6).**

### Phase 4: Accept NTP only from the three servers

Once any `ntp access-group` is configured, NTP access is granted only by the lists you name `[VERIFY]` this behavior on your release. A `peer` list that contains the three servers lets the switch synchronize with them and refuses NTP from every other source, including clients that would ask the switch for the time.

If other devices use this switch as their NTP server (check your design and their configurations), they lose their time source at step 4.2. Point them at the NTP servers first, or stop.

**Use a new access list.** Never edit the vty access list or any other existing list for NTP: a mistake there refuses SSH, not NTP.

```
! swap [NTP_ACL], 192.0.2.11, 192.0.2.12, 192.0.2.13 before applying
configure terminal
 ip access-list standard [NTP_ACL]
  permit host 192.0.2.11
  permit host 192.0.2.12
  permit host 192.0.2.13
  deny any
 end
show access-lists [NTP_ACL]
```

Then apply it. **Type it by hand**, after `show access-lists` above lists exactly the three servers.

```
! swap [NTP_ACL] before applying
! type by hand: check the access list above first
configure terminal
 ntp access-group peer [NTP_ACL]
 end
```

| Step | Command | Verification | Rollback |
|---|---|---|---|
| 4.1 | `ip access-list standard [NTP_ACL]` / `permit host 192.0.2.11` / `permit host 192.0.2.12` / `permit host 192.0.2.13` / `deny any` | `show access-lists [NTP_ACL]` lists exactly the three servers, then `deny any` | `no ip access-list standard [NTP_ACL]` |
| 4.2 | `ntp access-group peer [NTP_ACL]` `[VERIFY]` some IOS XE releases write it as `ntp access-group ipv4 peer [NTP_ACL]` | `show running-config \| include ntp access-group` shows the line | `no ntp access-group peer [NTP_ACL]` |
| 4.3 | Wait at least 10 minutes, then `show ntp associations` and `show ntp status` | The same server is still `*`, `reach` stays at or rises to `377` for all three, the clock is still synchronized. A `reach` that falls towards 0 means the list blocks the server: roll back 4.2 | Rollback of 4.2 |
| 4.4 | After GATE 4: `write memory` | Ends with `[OK]` | Before `write memory`: rollback column of 4.1 and 4.2. After it: section 4 |

Notes for phase 4:

- The internal clock address `127.127.1.1` needs a `permit` in the `peer` list only on switches that run `ntp master` (out of scope here) `[VERIFY]`. If GATE 4 fails, first check that each server address in the list matches `show ntp associations` exactly. To add an entry later, give it a sequence number below the `deny any` (for example `5 permit host 192.0.2.14`), or it lands after the `deny` and never matches.
- The `ntp access-group` list filters NTP only. It does not filter SSH and does not replace the vty access list from RB-003.
- If a monitoring host needs to query NTP status on the switch, add it to a separate `query-only` list `[VERIFY]` the keyword, never to the `peer` list.

> **GATE 4: send back `show access-lists [NTP_ACL]`, `show running-config | include ntp server|ntp source|ntp access-group|ntp authenticate|ntp trusted-key|ntp update-calendar`, and `show ntp associations` and `show ntp status` taken at least 10 minutes after step 4.2 (still synchronized, `reach` for all three servers). Then save (step 4.4).**

### Phase 5: Soak, retire old servers and update the calendar

Wait for the soak period your change rules set (for example one business day). Then remove the servers without a key that phase 1 found. **Type these lines by hand**, one per old server.

```
! swap [OLD_NTP_SERVER] before applying
! type by hand: one line per old server
configure terminal
 no ntp server [OLD_NTP_SERVER]
 end
```

On switches with a hardware calendar, let NTP keep it correct, so that the clock is right after a reload:

```
configure terminal
 ntp update-calendar
 end
```

| Step | Command | Verification | Rollback |
|---|---|---|---|
| 5.1 | After the soak: `show ntp status`, `show ntp associations` | Still synchronized, the same or another of the three servers selected. Log messages on your syslog server carry timestamps that match the other devices | n/a (read-only) |
| 5.2 | `no ntp server [OLD_NTP_SERVER]` for each old server | `show running-config \| include ntp server` lists only the three servers with `key 1` | `ntp server [OLD_NTP_SERVER]` with the line from the phase 1 backup |
| 5.3 | `ntp update-calendar` `[VERIFY]` the switch has a hardware calendar | After a few minutes `show calendar` matches `show clock` | `no ntp update-calendar` |
| 5.4 | `write memory` | Ends with `[OK]` | As 5.2 and 5.3, then `write memory` |

> **GATE 5: send back `show running-config | include ntp server|ntp source|ntp access-group|ntp authenticate|ntp trusted-key|ntp update-calendar`, `show ntp status` and `show ntp associations`. The change is closed when only the three authenticated servers are configured and the switch is synchronized to one of them.**

---

## 4. Rollback

| Where you are | What to do |
|---|---|
| Phase 1 | Nothing changed on the switch. |
| Phase 2 to 5, configuration not saved yet | Undo the steps with the rollback column of each table, newest step first. |
| Clock wrong after step 2.3 or after the first synchronization | Set it again from the reference clock with `clock set`. A clock change has no undo; removing NTP does not put the old time back. |
| Access to the switch changed after a clock or time zone change (a `time-range` opened or closed) | From the console: set the clock to the correct time, or remove the `time-range` keyword from the affected entry of the access list, then find out why step 1.6 missed it. |
| Not synchronized after phase 3 | Leave `ntp authenticate` on while you diagnose: turning it off lets the switch take time from servers without a key. Compare key ID, algorithm and secret on both sides, using `show ntp associations detail`, and fix the key. To go back completely: `no ntp server` for the three servers, `no ntp source`, `no ntp authenticate`, `no ntp trusted-key 1`, `no ntp authentication-key 1`, and the old server lines from the backup. The clock keeps its current value and runs on its own. |
| Not synchronized after phase 4 | `no ntp access-group peer [NTP_ACL]`, check synchronization again, then fix the list. |
| After `write memory` | Undo the lines by hand against the phase 1 backup, step by step from the rollback columns. Avoid copying the whole backup into `running-config`: it merges rather than replaces, and leaves the new lines in place. Save again when the configuration matches the backup. |

After any rollback, run the phase 1 checks again and record why the change was rolled back.

---

## 5. Notes

**Why there is no reload timer.** Unlike RB-003, no step here changes the address, the default gateway, the vty lines or the console line, so the session you work through stays as it is. A reload would not help either: it does not restore the old time. The access risk in this runbook comes only from time-based rules, and those steps run from the console.

**One planned jump, not an unplanned one.** NTP corrects small offsets gradually or with a small step. How a release reacts to a large offset at first synchronization (step at once, correct slowly, or refuse) differs `[VERIFY]`, so this runbook does not rely on it: above `[MAX_OFFSET]`, the clock is set by hand, in the window, after the time-dependent features were checked.

**Authentication.** With `ntp authenticate`, the switch accepts time only from servers whose packets carry a valid key that is listed in `ntp trusted-key`. MD5 is the oldest and most widely supported algorithm and the weakest; use SHA-2 where the release and the servers support it `[VERIFY]`. Authentication proves that the packet came from a holder of the key; it does not make a wrong server right, which is why there are three. The key is symmetric and shared by every client of the servers, so a key leaked from one switch lets someone pose as your servers to the whole fleet: never reuse it as the secret for TACACS+ or RADIUS, SNMP, `enable` or local users. `service password-encryption` does not protect it: type 7 is reversible, and IOS shows NTP keys in that form whether the service is on or not `[VERIFY]`. To rotate the key without a period without authentication, add a second key ID (`ntp authentication-key 2` with a new secret and `ntp trusted-key 2`), move the servers to `key 2`, and remove key 1 after the gate passes.

**Reading `show ntp associations`.** `*` the server the clock follows, `+` candidate, `#` selected, `-` rejected as an outlier, `x` falseticker, `~` configured `[VERIFY]` the symbols on your release. `reach` is an octal register of the last eight polls: `377` means all eight answered. `st 16` means the server itself is not synchronized.

**IPv6.** Servers can be given as IPv6 addresses, for example from `2001:db8:0:10::/64`, if the management interface has an IPv6 address `[VERIFY]`. An `ntp access-group` for IPv4 does not filter IPv6 NTP: add an IPv6 list as well.

**Next steps after this runbook:** central AAA with the local user as fallback (RB-005, planned), syslog to a central server with the new timestamps, and time monitoring (an alert when a switch loses synchronization).

**`[VERIFY]` items in this runbook:**

1. The algorithm keywords for `ntp authentication-key` on your release (`md5`, `hmac-sha2-256`, others) and on your servers.
2. That `ntp authenticate` stops the switch from selecting servers configured without `key`, checked in `show ntp associations detail`.
3. The wording that shows authentication in `show ntp associations detail`.
4. `ntp access-group` behavior once any type is configured, the `ipv4` keyword on IOS XE, and whether the `peer` list must permit `127.127.1.1` when the switch is not an NTP master.
5. How the release handles a large offset at first synchronization.
6. `show calendar` and `ntp update-calendar` on your platform (hardware calendar or not).
7. The default rule of `clock summer-time ... recurring` without further values.
8. `show clock detail` wording for the time source, and the meaning of `*` and `.` before the time.
9. `ntp server vrf Mgmt-vrf` and `ntp source` in the management VRF (Appendix A).
10. NTP on a stack (the active switch runs it for all members).
11. `show kron schedule`, `show event manager policy registered` and `show crypto pki certificates` on your release.
12. How the NTP key is shown in `show running-config` (clear text or type 7).
13. The symbols in `show ntp associations` on your release.
14. `query-only` and the other `ntp access-group` types.

**Check items 2, 4 and 5 in a lab before the change window, not during it.** They decide whether the switch takes time only from authenticated servers, whether the access group lets the servers through, and whether the clock jumps: when something goes wrong in the window, nobody reads release notes. This runbook stays a Draft until they are tested on hardware.

---

## Appendix A: NTP over the dedicated management port in Mgmt-vrf (IOS XE) `[VERIFY]`

If the switch is managed through the out-of-band port in `Mgmt-vrf` (RB-003, Appendix A), NTP has to use that VRF. Phases 1, 2, 4 and 5 stay the same; in phase 3 the source and server lines change:

```
! swap 192.0.2.11, 192.0.2.12, 192.0.2.13 before applying
configure terminal
 ntp source GigabitEthernet0/0
 ntp server vrf Mgmt-vrf 192.0.2.11 key 1 prefer
 ntp server vrf Mgmt-vrf 192.0.2.12 key 1
 ntp server vrf Mgmt-vrf 192.0.2.13 key 1
 end
show ntp associations
```

| Step | Command | Verification | Rollback |
|---|---|---|---|
| A.1 | `ping vrf Mgmt-vrf 192.0.2.11` (and the other two) instead of step 1.5 | Each server answers through the management port | n/a (read-only) |
| A.2 | `ntp source GigabitEthernet0/0` and `ntp server vrf Mgmt-vrf ...` instead of step 3.3 and 3.4 | As steps 3.4 and 3.5 | `no ntp server vrf Mgmt-vrf 192.0.2.11` (and the other two), `no ntp source` |

Notes for Appendix A:

- Without `vrf Mgmt-vrf`, the switch looks for the servers in the global routing table and never reaches them over the management port.
- Check the port name and the VRF name on your model with `show ip interface brief` and `show vrf` before you type the lines.

# RB-002: Software upgrade of a switch (Cisco IOS / IOS XE)

| Field | Value |
|---|---|
| ID | RB-002 |
| Title | Software upgrade of a switch |
| Platform | Cisco Catalyst switches, IOS XE (install mode and bundle mode) and IOS (classic) |
| Runbook version | 0.1 |
| Status | Draft, not lab-tested. Check every `[VERIFY]` item for your release. |
| Last reviewed | 2026-12-08 |

---

## 1. Purpose and scope

**Purpose.** Move a Cisco switch from its current software release to a target release, with a verified image, a state baseline taken before the change, a check after it, and a way back to the old release.

**Applies to:**

- Standalone Catalyst switches and switch stacks running IOS XE in **install mode** (boots `packages.conf`). This is path A.
- Catalyst switches running IOS XE in **bundle mode**, or classic IOS, that boot a single `.bin` image. This is path B.
- A switch you have console access to, in an approved maintenance window.

**Does not apply to:**

- In-service upgrades (ISSU, StackWise Virtual, redundant supervisors) and patches (SMU). These follow their own procedures in the vendor documentation.
- Converting a switch from bundle mode to install mode. It is possible on many IOS XE releases, but the steps differ by release `[VERIFY]`.
- ROMMON, bootloader, FPGA or firmware upgrades on their own. Some target releases require one first; phase 1 checks for it.
- Routers, wireless controllers, Nexus (NX-OS) and non-Cisco platforms.
- Resetting a switch to defaults. See RB-001.

**Result.** The switch (every member, for a stack) runs the target release, boots it after a reload, and forwards traffic as it did before the change. The old release stays available for rollback until the soak period ends.

---

## 2. Prerequisites and risk

**Prerequisites:**

1. **Console access** (physical or through a console server). If the new release does not boot or the management address does not come back, SSH is gone.
2. Change approval and a maintenance window, as your change rules require (`knowledge/local/constraints.md`). An upgrade always ends in a reload: plan for a full outage of the switch, longer for a stack.
3. **The target release chosen from its release notes**: supported on your model, supported upgrade path from your current release (direct, or through an intermediate release), license level and feature set unchanged, known caveats read, minimum ROMMON or bootloader version noted.
4. **The image file and its checksum from the vendor download page**, on a server the switch can reach: SCP, HTTP(S), FTP or TFTP. The examples use `192.0.2.10` as that server and `[IMAGE_FILE]` as the image name.
5. Enough free space in `flash:` for the new image (and, in install mode, for the packages it expands to). The old image stays until the soak period ends.
6. A configuration backup and a state baseline, both checked (phase 1). **This step is mandatory.**

**Impact.** Every port on the switch, or on every member of a stack, stops forwarding during the reload. Expect several minutes of outage per reload, and more when a ROMMON or firmware update runs during the first boot `[VERIFY]` the expected boot time in the release notes.

**Risks:**

| Risk | Effect | Mitigation |
|---|---|---|
| Corrupted or wrong image | Switch does not boot, or stops in ROMMON | Checksum checked on the switch against the vendor value (step 1.8); model and release checked against the release notes |
| Unsupported upgrade path or missing prerequisite (ROMMON, intermediate release) | Upgrade fails or the switch behaves unpredictably | Release notes read in prerequisite 3; current versions recorded in step 1.1 |
| Not enough space in `flash:` | Copy or install fails half-way | Free space checked in step 1.5; clean up only inactive files, never the running image |
| Boot variable points to a missing or wrong file | Switch stops in ROMMON after reload | `show boot` checked against `dir flash:` before the reload (steps 2A.3, 2B.3) |
| Configuration lost or changed by the new release | Features stop working after the upgrade | Configuration backup in phase 1, state baseline compared in phase 3 |
| Stack members on different releases | Members do not join the stack (version mismatch) | All members listed in step 1.3; install mode upgrades all members together `[VERIFY]` for your platform |
| Install mode left activated but not committed after the window | A running auto-abort timer reloads the switch into the old release on its own, outside the window | Timer checked after the reload (step 2A.5); `install commit` at the end of phase 3, inside the window (step 3.7) |
| Old release removed too early | No quick way back | Keep the old image or packages until the soak period ends (phase 4) |

---

## 3. Procedure

Work through the phases in order. Each phase ends with a gate: check the listed output before you go on. If an output does not match, stop and use section 4. Phase 2 has two paths: **2A** for install mode, **2B** for bundle mode and classic IOS. Step 1.1 tells you which one applies.

### Phase 1: Pre-checks, image and backup (mandatory)

The `show` commands in the first block can be pasted. **Type the `copy` and `verify` commands in the second block one at a time.** `copy` asks for the remote host, file names and the password, and pasted lines would land as answers to those prompts (for example as the name of the backup file).

```
show version
show running-config
show switch
show boot
dir flash:
show install summary
show install rollback
show interfaces status
show ip interface brief
show cdp neighbors
show spanning-tree summary
show etherchannel summary
show logging
```

```
! swap [HOSTNAME], [IMAGE_FILE], <your-user>, 192.0.2.10 before applying
! interactive: type one command at a time, do not paste
copy running-config scp://<your-user>@192.0.2.10/[HOSTNAME]-pre-upgrade.cfg
copy scp://<your-user>@192.0.2.10/[IMAGE_FILE] flash:[IMAGE_FILE]
verify /md5 flash:[IMAGE_FILE]
```

| Step | Command | Verification | Rollback |
|---|---|---|---|
| 1.1 | `show version` | Record model, current release, running image, uptime. On IOS XE, record the mode: install mode boots `packages.conf`, bundle mode boots a `.bin` file. | n/a (read-only) |
| 1.2 | `show running-config` | Captured to your workstation | n/a (read-only) |
| 1.3 | `show switch` (stacks only) | Every member listed as `Ready`, with its number, priority and role; all on the same release | n/a (read-only) |
| 1.4 | `show boot` `[VERIFY]` | BOOT path recorded: `flash:packages.conf` (install mode) or `flash:[OLD_IMAGE_FILE]` (bundle mode, classic IOS) | n/a (read-only) |
| 1.5 | `dir flash:` (on a stack, also `dir flash-[N]:` for each member `[VERIFY]`) | Free bytes reported at the end of the listing are enough for the new image (and, in install mode, for its expanded packages) | n/a (read-only) |
| 1.6 | `show install summary` and `show install rollback` (install mode only) | One committed release, nothing pending: no inactive or uncommitted packages left from an earlier change. **Write down the ID of the rollback point for the release that runs now** (`[ID]`): after the commit in step 3.7 it is the only way back to it (section 4) `[VERIFY]` the output format on your release | n/a (read-only) |
| 1.7 | `show interfaces status`, `show ip interface brief`, `show cdp neighbors`, `show spanning-tree summary`, `show etherchannel summary`, `show logging` | State baseline saved to your workstation: ports up, neighbors, spanning tree root and port roles, port channels, recent errors. Add the protocols this switch runs (routing neighbors, HSRP or VRRP, PoE) | n/a (read-only) |
| 1.8 | `copy running-config scp://<your-user>@192.0.2.10/[HOSTNAME]-pre-upgrade.cfg` | Copy reports bytes copied with no error; on the server the file opens and ends with `end` | n/a (no change on the switch) |
| 1.9 | `copy scp://<your-user>@192.0.2.10/[IMAGE_FILE] flash:[IMAGE_FILE]` | Copy completes; `dir flash:` shows the file with the size listed on the vendor download page | `delete flash:[IMAGE_FILE]` (only the new file, never the running image) |
| 1.10 | `verify /md5 flash:[IMAGE_FILE]` | The computed MD5 matches the value on the vendor download page character for character. Some releases also offer `verify /sha512` `[VERIFY]` | Mismatch: delete the file, copy it again, verify again. Never install an image that fails this check |

Notes for phase 1:

- `copy` asks for the destination file name and the password interactively. Do not put a password in the URL.
- TFTP works where SCP is not available, but it has no authentication or encryption and can be slow or fail on large images. Use it only on a management segment you trust.
- On a stack in bundle mode, copy the image to every member's flash `[VERIFY]` the member file system names with `dir ?`. In install mode, `install add` distributes the packages to the members.
- If free space is short, remove only files you can identify as unused, and never the running image or `packages.conf`. In install mode, `install remove inactive` cleans up packages that are not in use; it deletes files, so treat it as destructive (type it by hand, confirm the list it shows).
- The running configuration contains secrets in hashed or reversible form. Store the backup as you store any other secret-bearing file.

> **GATE 1: before phase 2, confirm that the configuration backup exists on 192.0.2.10 (or your server) and ends with `end`, that the state baseline is saved, that `verify /md5` matches the vendor value, that the target release and upgrade path are supported according to the release notes, and that console access works.**

### Phase 2A: Install mode (IOS XE, boots `packages.conf`)

Run this phase from the console. **Type the commands one at a time; never paste this block.** `install activate` reloads the switch and asks for confirmation, and pasted lines would land as answers to the prompts. The `! swap` line is a reminder only: `!` is a comment in IOS, so it blocks nothing.

```
! swap [IMAGE_FILE] before applying
! destructive: type one command at a time, do not paste
install add file flash:[IMAGE_FILE]
show install summary
show boot
install activate
```

| Step | Command | Verification | Rollback |
|---|---|---|---|
| 2A.1 | `install add file flash:[IMAGE_FILE]` | The command ends with a success message and no error; on a stack, for every member | `install remove inactive` removes the added packages (nothing is active yet) |
| 2A.2 | `show install summary` | The target release is listed as added and inactive; the current release is still active and committed `[VERIFY]` the state letters on your release | As 2A.1 |
| 2A.3 | `show boot` | BOOT path is still `flash:packages.conf` | Fix with `boot system flash:packages.conf` before you go on |
| 2A.4 | `install activate`. Confirm the reload prompt. On many releases an activation without commit starts an **auto-abort timer by default**, and `install activate auto-abort-timer [MINUTES]` sets its length `[VERIFY]` | The switch reloads; on the console the new release boots | Before you confirm: answer `n` and `install remove inactive`. After the reload: see GATE 2A and section 4 |
| 2A.5 | After the reload: `show install summary` | The new release is activated and not committed. Read whether an auto-abort timer is running and how much time is left `[VERIFY]` where your release shows it. When it expires, the switch reloads into the old release on its own. The time left must cover phase 3 and the commit in step 3.7 | Time left too short for phase 3: `install abort` now (section 4) and plan a longer window, rather than letting the switch reload on its own later |

**Point of no return: step 2A.4.** From the reload on, the way back is `install abort` (before commit) or the install rollback to the ID from step 1.6 (after commit), both of which reload the switch again (section 4).

Do **not** run `install commit` yet. It comes at the end of phase 3 (step 3.7), still inside the maintenance window. Until the commit, `install abort` returns the switch to the release that was committed before.

> **GATE 2A: after the reload, send back `show version` and `show install summary`. The new release must be running and listed as activated but not yet committed. State whether an auto-abort timer is running and the time left. If the switch does not boot, stops in ROMMON, or a stack member does not rejoin, stop and use section 4.**

### Phase 2B: Bundle mode and classic IOS (boots a `.bin` file)

Run this phase from the console. **Type the commands one at a time; never paste this block.** `reload` asks for confirmation, and pasted lines would land as answers to the prompts.

```
! swap [IMAGE_FILE], [OLD_IMAGE_FILE] before applying
! destructive: type one command at a time, do not paste
configure terminal
 no boot system
 boot system flash:[IMAGE_FILE]
 boot system flash:[OLD_IMAGE_FILE]
 end
write memory
show boot
reload
```

| Step | Command | Verification | Rollback |
|---|---|---|---|
| 2B.1 | `configure terminal` / `no boot system` / `boot system flash:[IMAGE_FILE]` / `boot system flash:[OLD_IMAGE_FILE]` / `end` | `show running-config \| include boot system` lists the new image first and the old image second, as a fallback if the new one fails to load `[VERIFY]` that your platform tries the next entry | `no boot system` / `boot system flash:[OLD_IMAGE_FILE]` |
| 2B.2 | `write memory` | `show startup-config \| include boot system` matches 2B.1 | Restore the old lines as in 2B.1, `write memory` |
| 2B.3 | `show boot` | BOOT path lists `flash:[IMAGE_FILE]` first, and that file exists in `dir flash:` | As 2B.2 |
| 2B.4 | `reload`. The configuration was saved in 2B.2, so the prompt "System configuration has been modified. Save?" should not appear. If it does, something changed after 2B.2: answer **`no`**, cancel the reload, and compare `show running-config` with `show startup-config` before you start again. Otherwise confirm the reload. | The switch reloads; on the console the new image loads | Before you confirm: restore the boot lines as in 2B.2. After the reload: section 4 |

**Point of no return: step 2B.4.** From the reload on, the way back is to point the boot variable at the old image and reload again (section 4).

Notes for phase 2B:

- On classic IOS switches that were installed from a `.tar` bundle (with a web interface directory), the vendor-documented method is `archive download-sw` `[VERIFY]` its keywords (`/overwrite`, `/reload`, `/leave-old-sw`) for your release. Prefer `/leave-old-sw` or a plain `.bin` copy, so the old image stays for rollback.
- On a stack in bundle mode, every member needs the same image and boot variable. A member that boots another release does not join the stack `[VERIFY]` whether your platform offers automatic upgrade of a mismatched member.

> **GATE 2B: after the reload, send back `show version` and `show boot`. The new image must be the running image, and every stack member must be on it.**

### Phase 3: Post-checks

```
show version
show switch
show install summary
show boot
show interfaces status
show ip interface brief
show cdp neighbors
show spanning-tree summary
show etherchannel summary
show logging
```

| Step | Command | Verification | Rollback |
|---|---|---|---|
| 3.1 | `show version` | Target release running; uptime matches the reload; on a stack, every member on the target release | Section 4 |
| 3.2 | `show switch` (stacks only) | Every member `Ready`, same numbers and roles as in step 1.3 | Section 4 |
| 3.3 | `show install summary` (install mode) or `show boot` (bundle mode, classic IOS) | Install mode: target release active, not yet committed; if an auto-abort timer runs, the time left still covers the rest of phase 3 and step 3.7. Bundle mode: BOOT path starts with `flash:[IMAGE_FILE]` | Section 4 |
| 3.4 | `show interfaces status`, `show ip interface brief`, `show cdp neighbors`, `show spanning-tree summary`, `show etherchannel summary` | Same as the phase 1 baseline: same ports up, same neighbors, same root and port roles, same port channels. Every difference is explained before you go on | Section 4 |
| 3.5 | `show logging` | No new errors, tracebacks or repeating messages since the reload. Messages about license or features not supported in the new release are a reason to stop | Section 4 |
| 3.6 | Test the services that depend on this switch: a client on an access port, a phone or access point on PoE, the management address over SSH | Each test works as before the change | Section 4 |

> **GATE 3: send back `show version`, `show interfaces status` and `show logging` and the result of your service tests. The upgrade passes when they match the phase 1 baseline.**

**Commit (install mode only, after GATE 3, still in the maintenance window).** Do not leave the switch activated but uncommitted after the window: a running auto-abort timer would reload it into the old release on its own, during working hours. Type the command by hand.

```
! type by hand: install commit, then show install summary
install commit
show install summary
```

| Step | Command | Verification | Rollback |
|---|---|---|---|
| 3.7 | `install commit` | `show install summary` lists the target release as activated and committed, with no auto-abort timer running `[VERIFY]` | From now on, `install abort` no longer applies. The way back is `install rollback to id [ID]` with the ID from step 1.6 (section 4), while the old packages are still in `flash:` |

> **GATE 3A (install mode): send back `show install summary`. The target release must be committed and no auto-abort timer running before you close the maintenance window.**

### Phase 4: Clean up (after the soak period)

Wait for the soak period your change rules set (for example one business day) before this phase. Until then, keep the old release in `flash:` for rollback. Use only the block for your mode. **Type the commands one at a time; never paste these blocks.** `install remove inactive` and `delete` remove files and ask for confirmation.

**Install mode:**

```
! destructive: type one command at a time, do not paste
install remove inactive
show install summary
dir flash:
```

**Bundle mode, classic IOS:**

```
! swap [IMAGE_FILE], [OLD_IMAGE_FILE] before applying
! destructive: type one command at a time, do not paste
configure terminal
 no boot system
 boot system flash:[IMAGE_FILE]
 end
write memory
show boot
delete flash:[OLD_IMAGE_FILE]
```

| Step | Command | Verification | Rollback |
|---|---|---|---|
| 4.1 | Install mode: `install remove inactive`. Read the list of files it offers to delete before you confirm. | `dir flash:` shows more free space; `show install summary` lists only the target release | None: the old packages are gone and the rollback point from step 1.6 no longer works. Copy the old image back and install it as in phase 2A |
| 4.2 | Bundle mode, classic IOS: `configure terminal` / `no boot system` / `boot system flash:[IMAGE_FILE]` / `end` / `write memory`, then `show boot` | `show boot` lists only the new image | Add the old image back as the second `boot system` entry |
| 4.3 | Bundle mode, classic IOS: `delete flash:[OLD_IMAGE_FILE]` | `dir flash:` no longer lists the old image | None for the deleted file: copy the old image back first |

> **GATE 4: send back `show version`, `show boot` and, in install mode, `show install summary`. The change is closed when they show only the target release, committed.**

---

## 4. Rollback

| Where you are | What to do |
|---|---|
| Phase 1 | Nothing changed except a new file in `flash:`. Delete it if you stop: `delete flash:[IMAGE_FILE]`. |
| Phase 2A, before you confirm the reload in 2A.4 | `install remove inactive` to remove the added packages. Check `show install summary`. |
| Phase 2A or 3, after the reload, before `install commit` (step 3.7) | `install abort`. It reloads the switch into the release that was committed before `[VERIFY]` on your release. An auto-abort timer may be running by default after `install activate` (step 2A.5) `[VERIFY]`; when it expires, it does the same as `install abort`. |
| After `install commit` (step 3.7, and during the soak period) | `show install rollback`, find the rollback point with the ID you wrote down in step 1.6 (the release that ran before the upgrade), then `install rollback to id [ID]` `[VERIFY]` the keywords on your release. It reloads the switch. Do not use `install rollback to committed`: after the commit, the committed point is the new release, so it does not take you back. Works only while the old packages are still in `flash:` (before step 4.1). |
| Phase 2B or 3, after the reload | `configure terminal` / `no boot system` / `boot system flash:[OLD_IMAGE_FILE]` / `end` / `write memory`, then `reload` (type each command by hand). Verify with `show version`. |
| Switch stops in ROMMON | The image or the boot variable is wrong. From the `switch:` prompt, boot by hand: `boot flash:packages.conf` (install mode) or `boot flash:[OLD_IMAGE_FILE]` (bundle mode, classic IOS) `[VERIFY]` the prompt and the file system name on your model. Once the switch is up, fix `boot system` before anything else. |
| Configuration missing or changed after the reload | Compare with the phase 1 backup. Restore missing lines by hand; avoid copying the whole backup into `running-config`, which merges rather than replaces. If the switch is unusable, roll back to the old release first, then compare again. |

After any rollback, repeat phase 3 against the phase 1 baseline and record why the upgrade was rolled back.

---

## 5. Notes

**Install mode vs bundle mode.** In install mode the switch boots `packages.conf`, which points to packages expanded in `flash:`; the `install` commands add, activate, commit, abort and roll back releases. In bundle mode the switch boots the `.bin` file directly. The same image file can be used in either mode. Many Catalyst IOS XE platforms recommend install mode `[VERIFY]` for your platform and release.

**The one-step form.** `install add file flash:[IMAGE_FILE] activate commit` adds, activates and commits in one command and one reload. It is shorter, but it commits before you have checked anything: the only way back is the install rollback. This runbook keeps the three steps apart so that `install abort` stays available until phase 3 passes.

**Do not remove the old release early.** `install remove inactive` (install mode) and `delete flash:[OLD_IMAGE_FILE]` (bundle mode) remove the quick way back. Run them only in phase 4.

**ROMMON and firmware.** Some target releases require a newer ROMMON or bootloader, and some upgrade it automatically during the first boot. Do not power off the switch while that runs. Check the release notes for your model.

**Configuration changes between releases.** A new release can rename commands, change defaults or drop features. The release notes list them; the phase 3 comparison with the baseline is what catches the ones that affect you.

**`[VERIFY]` items in this runbook:**

1. Converting bundle mode to install mode on your release (out of scope here).
2. Expected boot time, and whether a ROMMON or firmware update runs during the first boot.
3. Whether install mode upgrades all stack members together on your platform.
4. `show boot` output and command name on your platform (some IOS XE platforms use `show bootvar`).
5. File system names of stack members (`flash-[N]:`).
6. Whether `verify /sha512` is available on your release, in addition to `verify /md5`.
7. State letters and wording in `show install summary` on your release.
8. Whether `install activate` starts an auto-abort timer by default, its default length, where `show install summary` shows the time left, and whether `install activate auto-abort-timer` is available, with its range, on your release.
9. Whether your platform tries the second `boot system` entry when the first image fails to load.
10. `archive download-sw` keywords on classic IOS.
11. Automatic upgrade of a mismatched stack member on your platform.
12. `install abort` behavior on your release.
13. `install rollback` keywords and rollback points on your release.
14. ROMMON prompt, `boot` syntax and file system name on your model.

**Check items 8, 12, 13 and 14 in a lab before the change window, not during it.** They are the emergency path: when something goes wrong in the window, nobody reads release notes. This runbook stays a Draft until they are tested on hardware.

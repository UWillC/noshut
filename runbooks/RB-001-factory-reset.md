# RB-001: Factory reset of an access switch (Cisco IOS / IOS XE)

| Field | Value |
|---|---|
| ID | RB-001 |
| Title | Factory reset of an access switch |
| Platform | Cisco Catalyst access switches, IOS (classic) and IOS XE |
| Runbook version | 0.1 |
| Status | Draft, not lab-tested. Check every `[VERIFY]` item for your release. |
| Last reviewed | 2026-12-01 |

---

## 1. Purpose and scope

**Purpose.** Return a Cisco access switch to its default configuration: no startup configuration, no VLAN database, the boot image kept. Typical reasons: re-deploying a switch to a new role, handing it back to the spare pool, or starting clean after a lab test.

**Applies to:**

- Standalone Catalyst access switches and switch stacks running IOS or IOS XE, in either install mode or bundle mode (IOS XE).
- A switch you have console access to, and the right to erase.

**Does not apply to:**

- Secure erasure before resale, return to the vendor (RMA) or disposal. `write erase` is not a secure wipe; see Appendix A (IOS XE `factory-reset`, and what to do on classic IOS).
- Recovering a switch whose enable secret is unknown. See Appendix B (ROMMON path).
- Image changes or upgrades (see RB-002), routers, wireless controllers, Nexus (NX-OS) and non-Cisco platforms.

**Result.** After the reset the switch boots its existing image, has no startup configuration, has only the default VLANs, and offers the initial configuration dialog on the console.

---

## 2. Prerequisites and risk

**Prerequisites:**

1. **Console access** (physical or through a console server). The management IP address goes away with the configuration; SSH alone is not enough.
2. Change approval and a maintenance window, as your change rules require (`knowledge/local/constraints.md`).
3. A place for the backup: an SCP or TFTP server reachable from the switch, or a USB stick on models with a USB port `[VERIFY]`. The examples use `192.0.2.10` as the backup server.
4. A list of what is connected: uplinks, access ports in use, PoE devices (phones, access points, cameras).
5. **A configuration backup that you have checked (phase 1). This step is mandatory.** Do not start phase 2 without it, even for a switch you think is unused.

**Impact.** Every port on the switch stops forwarding as configured. Users, phones and access points behind it lose service until the switch is reconfigured or replaced. Plan for a full outage of the switch.

**Risks:**

| Risk | Effect | Mitigation |
|---|---|---|
| No usable backup | Configuration cannot be restored | Phase 1 backup, verified by size and content before any erase |
| Answering `yes` to "Save?" at reload | Running configuration is written back, the reset does nothing | Answer `no` (step 2.4) and verify in phase 3 |
| Boot variable points to a missing image | Switch stops in ROMMON after reload | Check `show boot` against `dir flash:` (step 1.5) before erasing |
| Default switch left connected to production | After `write erase` and `reload` every port, uplinks included, comes up enabled (`no shutdown`) in VLAN 1 with default spanning tree and DTP settings, on a live network | Physically unplug the uplink cables before the reload (step 2.1). A `shutdown` in the running configuration does not survive `write erase` and `reload`. Check that the uplinks are still unplugged in step 2.4, at GATE 2 and in step 3.6, and reconnect them only after a baseline is applied |
| VLAN database restored later with a high VTP revision | Can overwrite VLANs on other switches in the same VTP domain | Note the VTP mode and revision in phase 1; see section 5 |
| Secrets and keys left in memory | A reset switch is not clean enough to leave your control | Use Appendix A for decommissioning |

---

## 3. Procedure

Work through the phases in order. Each phase ends with a gate: check the listed output before you go on. If an output does not match, stop and use section 4.

### Phase 1: Pre-checks and configuration backup (mandatory)

```
! swap [HOSTNAME], <your-user>, 192.0.2.10 before applying
show version
show running-config
show startup-config
show switch
show vtp status
show boot
dir flash:
copy running-config scp://<your-user>@192.0.2.10/[HOSTNAME]-running.cfg
copy startup-config scp://<your-user>@192.0.2.10/[HOSTNAME]-startup.cfg
copy flash:vlan.dat scp://<your-user>@192.0.2.10/[HOSTNAME]-vlan.dat
```

| Step | Command | Verification | Rollback |
|---|---|---|---|
| 1.1 | `show version` | Record model, OS version, image file, install or bundle mode, uptime | n/a (read-only) |
| 1.2 | `show running-config`, `show startup-config` | Both captured to your workstation; note any difference between them (unsaved changes) | n/a (read-only) |
| 1.3 | `show switch` (stacks only) | Member numbers, priorities and roles recorded | n/a (read-only) |
| 1.4 | `show vtp status` | VTP version, mode (server, client, transparent, off) and configuration revision recorded | n/a (read-only) |
| 1.5 | `show boot` `[VERIFY]` and `dir flash:` | The BOOT path names a file that exists in `dir flash:` (an image `.bin`, or `packages.conf` in install mode). Note whether `vlan.dat` exists. | n/a (read-only) |
| 1.6 | `copy running-config scp://<your-user>@192.0.2.10/[HOSTNAME]-running.cfg` | Copy reports bytes copied with no error; on the server the file opens and ends with `end` | n/a (no change on the switch) |
| 1.7 | `copy startup-config scp://<your-user>@192.0.2.10/[HOSTNAME]-startup.cfg` | Same as 1.6 | n/a |
| 1.8 | `copy flash:vlan.dat scp://<your-user>@192.0.2.10/[HOSTNAME]-vlan.dat` (only if `vlan.dat` exists) | File on the server has the same size as in `dir flash:` | n/a |

Notes for phase 1:

- `copy` asks for the destination file name and the password interactively. Do not put a password in the URL.
- Where SCP is not available, TFTP works the same way (`copy running-config tftp://192.0.2.10/[HOSTNAME]-running.cfg`); TFTP has no authentication or encryption, so use it only on a management segment you trust.
- On a stack, `vlan.dat` lives on the active member's flash `[VERIFY]` the path with `dir flash:` and, if needed, `dir flash-[N]:`.
- The running configuration contains secrets in hashed or reversible form. Store the backup as you store any other secret-bearing file.

> **GATE 1: before phase 2, confirm that the backup files exist on 192.0.2.10 (or your server), that their sizes are not zero, that the running-config backup ends with `end`, and that the BOOT path from `show boot` exists in `dir flash:`.**

### Phase 2: Erase and reload

Run this phase from the console. **Type the commands one at a time; never paste this block.** `delete`, `write erase` and `reload` ask for confirmation, and pasted lines would land as answers to those prompts. The `! swap` line below is a reminder only: `!` is a comment in IOS, so it blocks nothing.

```
! swap [UPLINK_PORTS] before applying
! destructive: type one command at a time, do not paste
configure terminal
 interface range [UPLINK_PORTS]
  shutdown
 end
delete flash:vlan.dat
write erase
show boot
reload
```

| Step | Command | Verification | Rollback |
|---|---|---|---|
| 2.1 | Shut the uplinks (`interface range [UPLINK_PORTS]` / `shutdown`), then **physically unplug the uplink cables** and label them. The `shutdown` only protects you until the reload: it lives in the running configuration and is gone after `write erase` and `reload`. | `show interfaces status` shows the uplinks as `notconnect` (not only `disabled`) | Plug the cables back in, `no shutdown` on the same ports |
| 2.2 | `delete flash:vlan.dat` (confirm the prompts) | `dir flash:` no longer lists `vlan.dat` | Copy the phase 1 file back: `copy scp://<your-user>@192.0.2.10/[HOSTNAME]-vlan.dat flash:vlan.dat` |
| 2.3 | `write erase` (same as `erase startup-config`; confirm the prompt) | `show startup-config` reports that the startup configuration is not present `[VERIFY]` the exact message | `copy running-config startup-config` (the running configuration is still intact until the reload) |
| 2.4 | Check once more that the uplink cables are unplugged (`show interfaces status`: uplinks `notconnect`). Then `show boot` and `reload`. At "System configuration has been modified. Save? [yes/no]" answer **`no`**. Confirm the reload. | The switch starts the reload; on the console the boot messages appear | Before you confirm the reload: `copy running-config startup-config`, restore `vlan.dat` as in 2.2 |

**Point of no return: step 2.4.** After the reload the running configuration is gone. From then on, recovery means restoring the phase 1 backup (section 4).

Notes for phase 2:

- Answering `yes` at "Save?" writes the running configuration back to NVRAM and undoes step 2.3. If that happens, run `write erase` again and reload.
- On a stack, `write erase` and `reload` apply to the whole stack. Member numbers survive the reset `[VERIFY]`.

> **GATE 2: after the reload, send back the console output from the end of the boot up to the first prompt. It should show the initial configuration dialog (`Would you like to enter the initial configuration dialog? [yes/no]:`). Confirm that the uplink cables are still unplugged: the switch now has every port enabled in VLAN 1.**

### Phase 3: Post-checks

Answer `no` to the initial configuration dialog (and `yes` to terminate autoinstall if asked), then:

```
enable
show startup-config
show running-config
show vlan brief
show vtp status
dir flash:
show boot
show interfaces status
```

| Step | Command | Verification | Rollback |
|---|---|---|---|
| 3.1 | `show startup-config` | No startup configuration present | Section 4 |
| 3.2 | `show running-config` | Default hostname (`Switch`), no `enable secret`, no `username`, no `ip address` on any VLAN interface | Section 4 |
| 3.3 | `show vlan brief` | Only VLAN 1 and the default VLANs 1002 to 1005 (on platforms that still list them `[VERIFY]`) | Section 4 |
| 3.4 | `show vtp status` | Default VTP mode, empty domain name, configuration revision 0 | Section 4 |
| 3.5 | `dir flash:` and `show boot` | The boot image is still there; BOOT path unchanged. A new `vlan.dat` may appear once VLAN changes are made: that is expected. | n/a |
| 3.6 | `show interfaces status` | The uplinks are `notconnect`: the cables are still unplugged | Unplug them now, before anything else |

Notes for phase 3:

- On IOS XE switches with Plug and Play (PnP), a switch without configuration may start PnP discovery and fill the console with messages. Stop it with `pnpa service discovery stop` `[VERIFY]` if you do not use PnP.
- Before the switch goes back to any network, give it at least a hostname, a management address and an `enable secret <your-secret>`, or apply your standard baseline. Reconnect the uplinks only after that, and only with the uplink ports configured for their role.

> **GATE 3: send back the output of `show running-config`, `show vlan brief` and `show interfaces status`. The reset is done when the first two match the defaults above and the uplinks are still `notconnect`.**

---

## 4. Rollback

| Where you are | What to do |
|---|---|
| Phase 1 | Nothing changed on the switch. Stop. |
| Phase 2, before you confirm the reload in step 2.4 | `copy running-config startup-config`; if `vlan.dat` was deleted, copy it back from the backup; plug the uplink cables back in and `no shutdown` on the uplinks. Verify with `show startup-config` and `dir flash:`. |
| After the reload | Restore from the phase 1 backup over the console (steps below). |
| Switch stops in ROMMON | The boot image or BOOT variable is wrong. Boot an image by hand from ROMMON (Appendix B, step B.2) and fix `boot system` before anything else. |

**Restore after the reload:**

Type these commands one at a time; the `copy` and `reload` commands ask for confirmation.

```
! swap [HOSTNAME], [MGMT_VLAN], [MGMT_PORT], 192.0.2.21, 192.0.2.10 before applying
! destructive: type one command at a time, do not paste
configure terminal
 vlan [MGMT_VLAN]
 exit
 interface [MGMT_PORT]
  switchport mode access
  switchport access vlan [MGMT_VLAN]
  no shutdown
 exit
 interface vlan [MGMT_VLAN]
  ip address 192.0.2.21 255.255.255.0
  no shutdown
 end
copy scp://<your-user>@192.0.2.10/[HOSTNAME]-vlan.dat flash:vlan.dat
copy scp://<your-user>@192.0.2.10/[HOSTNAME]-startup.cfg startup-config
reload
```

1. After the reset the management VLAN does not exist (`vlan.dat` was deleted), the uplinks are unplugged and no port is in that VLAN. Create the VLAN, put one access port (`[MGMT_PORT]`) into it, and connect that port with a cable to a management segment that reaches the backup server. Do not reconnect the production uplinks for this.
2. Give the switch a temporary address in that VLAN (the `192.0.2.21` above is an example). Where the server is on another subnet, add a default gateway too: `ip default-gateway 192.0.2.1`. Check with `ping 192.0.2.10` before you copy.
3. Copy `vlan.dat` back first (if you backed it up), then the startup configuration.
4. Reload and answer `no` at "Save?", so the restored startup configuration is the one that loads.
5. Verify against phase 1: `show running-config` matches the backup, `show vlan brief` and `show vtp status` match the values you recorded. Only then unplug the temporary management cable and reconnect the uplinks.

Copying the backup into `running-config` instead of `startup-config` merges it with the current configuration rather than replacing it: commands in the backup are added, defaults that the backup relies on by leaving them out are not reset, and commands that depend on order can fail. Prefer `startup-config` and a reload.

---

## 5. Notes

**Why `vlan.dat` matters.** Catalyst switches keep VLAN definitions (VLANs 1 to 1005, and in VTP version 3 also extended VLANs) in `flash:vlan.dat`, not only in the configuration. `write erase` leaves it in place, so a switch reset without step 2.2 comes back with all its old VLANs and its old VTP revision.

**VTP risk when restoring.** A restored `vlan.dat` brings back the old VTP configuration revision. If that switch joins a VTP domain in server or client mode with a higher revision than the domain, it can overwrite the VLAN database on other switches. Before reconnecting a restored switch to a VTP domain, check `show vtp status` and, if in doubt, set `vtp mode transparent` first.

**IOS vs IOS XE.** The commands in phases 1 to 3 are the same on classic IOS and IOS XE Catalyst switches. Differences are in boot handling (install mode uses `packages.conf`, bundle mode a `.bin` file), in the ROMMON variables (Appendix B), and in `factory-reset` (IOS XE only, Appendix A).

**Not a secure wipe.** `write erase` removes the startup configuration. Images, other files in flash, crash files, certificates and license data can stay. For a switch leaving your control, use Appendix A.

**`[VERIFY]` items in this runbook:**

1. `show boot` output and command name on your platform (some IOS XE platforms use `show bootvar`).
2. USB backup support and device name (`usbflash0:`) on your model.
3. Location of `vlan.dat` on stack members (`flash:` vs `flash-[N]:`).
4. The exact `show startup-config` message after `write erase`.
5. Whether member numbers survive the reset on your stack platform.
6. Whether VLANs 1002 to 1005 are listed in `show vlan brief` on your release.
7. `pnpa service discovery stop` availability and behavior on your IOS XE release.
8. `factory-reset` keywords and what each one erases on your IOS XE release (Appendix A).
9. ROMMON key sequence, prompts and variable names on your model (Appendix B).

---

## Appendix A: Secure decommissioning with `factory-reset` (IOS XE)

Use this instead of phase 2 when the switch leaves your control (resale, RMA, disposal). Do phase 1 first, including the backup.

Run it from the console. **Type the command by hand; never paste it.** `factory-reset` asks for confirmation, and a pasted line would land as the answer to that prompt.

```
! destructive: type one command at a time, do not paste
factory-reset all
```

- Available on Catalyst IOS XE switches from 16.x on; IOS XE 17.x adds further keywords (for example `factory-reset all secure`) `[VERIFY]` the keywords for your release with `factory-reset ?`.
- Depending on the keyword and release it erases the startup configuration, `vlan.dat`, user files in flash, crash files, licenses and, with some keywords, the boot image `[VERIFY]`. If the image is erased, the switch stops in ROMMON and needs an image loaded over the management port or USB before it can boot again.
- The command reloads the switch and can take a long time on large flash. Do not power it off while it runs.
- Verify with the console: the switch boots to the initial configuration dialog, or to ROMMON if the image was removed. Record the result for your asset records.

**Classic IOS (for example the 2960 and 3750 families).** There is no built-in secure erase. `write erase` and deleting `vlan.dat` are not enough for a switch leaving your control. Follow your disposal policy: physical destruction of the flash or the device, or a vendor or certified disposal service.

**For any switch leaving your control, on any platform,** whether or not the erase could be confirmed:

1. Treat the secrets that were in its configuration as exposed and rotate them: TACACS+ and RADIUS keys, SNMP communities and SNMPv3 credentials, local accounts and the enable secret if shared with other devices, routing protocol and VPN pre-shared keys.
2. Deregister its licenses (for example Smart Licensing) so they can move to another device.
3. Revoke the device certificates it held, and remove the device from monitoring, AAA clients and your inventory.

## Appendix B: ROMMON path (enable secret unknown, or the switch does not boot)

Use this only when you cannot log in with enable rights or the switch stops in ROMMON, and only on equipment you own or are authorized to recover; follow your change and asset rules. You need physical access and a console cable. If password recovery has been disabled with `no service password-recovery`, the switch offers to erase its configuration instead of skipping it; accept that only if you have a backup or do not need the configuration.

**B.1 Classic IOS Catalyst (for example the 2960 and 3750 families) `[VERIFY]`:**

1. Power off. Hold the **Mode** button, power on, and release it when the console shows the `switch:` prompt.
2. `flash_init`
3. `dir flash:` to see `config.text` (the startup configuration) and `vlan.dat`.
4. `rename flash:config.text flash:config.text.old` (keeps a copy) or `delete flash:config.text`.
5. `delete flash:vlan.dat`
6. `boot`, then continue with phase 3 of this runbook.

**B.2 IOS XE Catalyst (for example the 9200 and 9300 families) `[VERIFY]`:**

1. Power off. Hold the **Mode** button, power on, and release it when the console shows the `switch:` (ROMMON) prompt.
2. `SWITCH_IGNORE_STARTUP_CFG=1`, then `boot` (or `boot flash:packages.conf` / `boot flash:[IMAGE_FILE]` if the BOOT variable is wrong).
3. The switch boots without its startup configuration. Answer `no` to the initial configuration dialog, then run phase 2 steps 2.2 and 2.3 (`delete flash:vlan.dat`, `write erase`).
4. Clear the ignore flag before the next reload: `configure terminal` / `no system ignore startupconfig switch all` / `end` `[VERIFY]` the command for your release.
5. `reload`, answer `no` at "Save?", and continue with phase 3.

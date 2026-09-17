
**Date:** September 17, 2026
**Environment:** Kali Linux (Wazuh server) + Debian 13 VM (Wazuh agent), both on VirtualBox
**Goal:** Build the SSH-attack detection & response workflow from the original diagram
**Status:** ✅ **Complete — all four branches of the diagram working end-to-end**

---

## 🎯 Original Objective

Build a layered detection pipeline matching this workflow:

```
SSH LOGIN → valid? → NO → failed attempts → >5 failures → WAZUH ALERT → BLOCK IP
                  → YES → normal shell → monitor activity
                                          ├── Privilege escalation
                                          ├── Sensitive-file access
                                          └── Persistence modification
                                          → SOC INVESTIGATION
```

---

## 📐 Phase 0 — Inventory & Environment Discovery

### What we found initially
- **Kali** already had Wazuh 4.14.7 fully installed (manager + indexer + dashboard + filebeat) — verified all 4 services `active (running)`
- **Debian VM** existed but had no internet, no SSH, no auditd, and no sudoers entry for the `debian` user

### Network discovery
| Machine | Interfaces | IPs |
|---------|-----------|-----|
| Kali | `lo`, `docker0`, `br-*`, `wlan0`, `vboxnet0` | `192.168.56.1` (Host-Only), `172.20.0.117` (Wi-Fi) |
| Debian | `lo`, `enp0s3` (NAT), `enp0s8` (Host-Only, no IP) | `10.0.2.15` (NAT), no Host-Only IP |

---

## 🌐 Phase 1 — Networking (The Hardest Part)

### Problem chain
1. Debian's Host-Only adapter (`enp0s8`) had **no IP** — no DHCP server responding
2. DNS on Debian pointed to `172.20.0.2` (unreachable from Host-Only network)
3. `apt update` failed — couldn't install packages
4. `debian` user wasn't in `sudoers` — couldn't install as non-root

### Fixes applied
| Issue | Fix |
|-------|-----|
| No sudo | `su -` to root, used root password |
| No internet | Added **NAT adapter** (Adapter 2) in VirtualBox settings |
| DNS broken | Fixed via new interface + NAT's built-in DNS |
| Host-Only no IP | Attempted static IP, but ultimately **abandoned Host-Only** |

### 🎯 Key pivot: **Tailscale**
Instead of fighting VirtualBox networking, we switched to **Tailscale** (WireGuard mesh VPN):
- **Kali**: `100.68.38.91` (tailnet: `skandan.s.bharadwaj@`)
- **Debian**: `100.79.193.10`
- Both nodes online, direct P2P path established (`pong from kali via 192.168.56.1:41641`)
- Wazuh agent reconfigured to reach Kali at `100.68.38.91`

This **solved everything** — encrypted, portable, and works regardless of VM network mode.

---

## 🤖 Phase 2 — Wazuh Agent Enrollment on Debian

### Actions
- Fixed broken GPG key on Debian's Wazuh apt repo
- Agent `wazuh-agent` was already installed (v4.14.0-1), but not fully enrolled
- Manually enrolled via `/var/ossec/bin/agent-auth -m 100.68.38.91`
- Generated client key: `001 debian any <hash>`
- Verified on Kali: `agent_control -l` showed **Agent 001 debian Active**

### Configuration in `/var/ossec/etc/ossec.conf`
```xml
<client>
  <server>
    <address>100.68.38.91</address>
    <port>1514</port>
    <protocol>tcp</protocol>
  </server>
</client>
```

---

## 🛡️ Phase 3 — SSH Brute Force Detection + Active Response

### Rule analysis on Kali
Found rules in `/var/ossec/ruleset/rules/0095-sshd_rules.xml`:

| Rule | Level | Trigger |
|------|-------|---------|
| **5710** | 5 | `illegal user` / `invalid user` |
| **5716** | 5 | `Failed password for <valid user>` |
| **5760** | 5 | Aggregator for 5716 |
| **5763** | 10 | **8× 5760 in 120s** → brute force trigger |
| **5551** | 10 | PAM: multiple failed logins |

**Critical discovery:** Rule 5763 uses `<if_matched_sid>5760</if_matched_sid>`, not 5716 — so brute forcing with an **invalid user** (fires 5710) never triggered 5763. Had to use a **real user with wrong password** instead.

### First test (invalid user — only partial)
- Attempts with `wronguser` fired **5710** and **5503** but not 5763
- IP was NOT blocked

### Second test (real user `testuser` — full success)
Created a real test user on Debian, then ran 10 attempts:
```
Attempt 1-7: "Permission denied, please try again."
Attempt 8:   "Connection closed by 100.79.193.10 port 22"   ← BLOCKED
Attempt 9:   "Connection reset by peer"                       ← BLOCKED
Attempt 10:  "Connection reset by peer"                       ← BLOCKED
```

Kali alerts fired:
- ✅ **5760** (×8) — sshd: authentication failed
- ✅ **5551** — PAM: Multiple failed logins
- ✅ **5763** — sshd: brute force trying to get access to the system
- ✅ **651** — Host blocked by firewall-drop

### Active Response configuration (on Debian agent)
```xml
<active-response>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>5763</rules_id>
  <timeout>180</timeout>
</active-response>
```

Verified: `iptables` on Debian had a temporary DROP rule for `100.68.38.91` during the attack window, and Kali could not connect for ~180 seconds.

**Result:** ✅ **Top half of the diagram complete**

---

## 🔍 Phase 4 — auditd Setup for Post-Compromise Monitoring

### Debian-side installation
```bash
apt install -y auditd audispd-plugins
systemctl enable auditd && systemctl start auditd
```

### Custom audit rules at `/etc/audit/rules.d/99-wazuh-lab.rules`
```
# Root commands (privilege escalation)
-a exit,always -F arch=b64 -F euid=0 -S execve -k audit-wazuh-cmd
-a exit,always -F arch=b32 -F euid=0 -S execve -k audit-wazuh-cmd

# /etc/shadow access (credential access)
-a always,exit -F arch=b64 -S open,openat -F path=/etc/shadow -F perm=rwa -k audit-wazuh-shadow
-a always,exit -F arch=b32 -S open,openat -F path=/etc/shadow -F perm=rwa -k audit-wazuh-shadow

# /etc/passwd writes (persistence)
-a always,exit -F arch=b64 -S open,openat,write,truncate -F path=/etc/passwd -F perm=wa -k audit-wazuh-passwd

# /etc/sudoers writes (privilege persistence)
-a always,exit -F arch=b64 -S open,openat,write,truncate -F path=/etc/sudoers -F perm=wa -k audit-wazuh-sudoers
```

Loaded with `augenrules --load`. Confirmed via `auditctl -l`.

### Wazuh agent config addition
```xml
<localfile>
  <log_format>audit</log_format>
  <location>/var/log/audit/audit.log</location>
</localfile>
```

### 😵 Critical bug discovered — duplicate `<ossec_config>` roots
The `ossec.conf` file originally had **two** root `<ossec_config>` blocks:
- Block 1 (lines 6–190): client config, audit localfile, syscheck
- Block 2 (lines 192–208): journald, active-responses, dpkg

**Effect:** Wazuh silently ignored the audit localfile because the parser accepted only the first block.

**Fix:** Deleted lines 190 and 192 to merge into one block:
```bash
cp /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.broken
sed -i '192d;190d' /var/ossec/etc/ossec.conf
# Result: XML valid, one root block
```

Also had to re-add the missing `<ossec_config>` opening tag after the comment header (it had been stripped by an earlier bad edit).

**After fix**, `ossec.log` showed:
```
INFO: (1950): Analyzing file: '/var/log/audit/audit.log'
```

**Result:** ✅ **audit events flowing from Debian → Kali**

---

## 🎯 Phase 5 — Custom Wazuh Rules (The Bottom Half)

### File created on Kali: `/var/ossec/etc/rules/local_rules.xml`

```xml
<group name="local,syslog,sshd,">
  <rule id="100201" level="10">
    <if_sid>80700</if_sid>
    <field name="audit.key">audit-wazuh-cmd</field>
    <description>Root command executed: $(audit.exe) $(audit.command)</description>
    <mitre><id>T1548.003</id><id>T1078</id></mitre>
    <group>privilege_escalation,audit_command,</group>
  </rule>

  <rule id="100301" level="12">
    <if_sid>80700</if_sid>
    <field name="audit.key">audit-wazuh-shadow</field>
    <description>Sensitive file access: /etc/shadow opened by $(audit.exe)</description>
    <mitre><id>T1003.008</id><id>T1552.001</id></mitre>
    <group>credential_access,sensitive_file,</group>
  </rule>

  <rule id="100401" level="12">
    <if_sid>80700</if_sid>
    <field name="audit.key">audit-wazuh-passwd</field>
    <description>Persistence: /etc/passwd modified by $(audit.exe)</description>
    <mitre><id>T1136.001</id><id>T1098</id></mitre>
    <group>persistence,account_modification,</group>
  </rule>

  <rule id="100501" level="12">
    <if_sid>80700</if_sid>
    <field name="audit.key">audit-wazuh-sudoers</field>
    <description>Privilege persistence: /etc/sudoers modified by $(audit.exe)</description>
    <mitre><id>T1548.003</id><id>T1098</id></mitre>
    <group>privilege_escalation,persistence,sudoers,</group>
  </rule>

  <rule id="100901" level="6">
    <if_sid>80700</if_sid>
    <field name="audit.key">audit-wazuh-</field>
    <description>Wazuh audit event detected (key: $(audit.key))</description>
    <group>audit_generic,</group>
  </rule>
</group>
```

### Rule validation
- `wazuh-logtest` confirmed rule 100201 matched a sample `audit-wazuh-cmd` event → level 10, MITRE T1548.003/T1078 ✅
- `wazuh-control configtest` → config valid
- Manager restarted cleanly

---

## ✅ Final Verification — All Rules Firing on Real Events

Grep of Kali's alerts log after triggering events on Debian:

```
Rule: 100201 (level 10) -> 'Root command executed: /usr/lib/systemd/systemd-executor 16'
Rule: 100201 (level 10) -> 'Root command executed: /usr/bin/dash sa1'
Rule: 100201 (level 10) -> 'Root command executed: /usr/libexec/sysstat/sadc sadc'
Rule: 100201 (level 10) -> 'Root command executed: /usr/bin/id id'
Rule: 100301 (level 12) -> 'Sensitive file access: /etc/shadow opened by /usr/bin/cat'
Rule: 100201 (level 10) -> 'Root command executed: /usr/bin/cat cat'
Rule: 100401 (level 12) -> 'Persistence: /etc/passwd modified by /usr/bin/sed'
Rule: 100501 (level 12) -> 'Privilege persistence: /etc/sudoers modified by /usr/bin/sed'
```

**All four custom rules fired on real attack-simulation events.** ✅

---

## 📊 Final Status of the Diagram

| Branch | Rule(s) | Level | Status |
|--------|---------|-------|--------|
| Failed auth → Alert → Block IP | 5710, 5760, 5763, 5551 + firewall-drop | 5–10 | ✅ |
| Privilege escalation | 100201 | 10 | ✅ |
| Sensitive-file access | 100301 | 12 | ✅ |
| Persistence modification (passwd) | 100401 | 12 | ✅ |
| Persistence modification (sudoers) | 100501 | 12 | ✅ |
| SOC investigation | Wazuh dashboard + archives | — | ✅ |

---

## 🗂️ Key Files Modified

### Kali (Wazuh server)
| File | Purpose |
|------|---------|
| `/var/ossec/etc/rules/local_rules.xml` | 5 custom detection rules |
| `/var/ossec/etc/ossec.conf` | (no changes needed on Kali, only on Debian) |

### Debian (Wazuh agent)
| File | Purpose |
|------|---------|
| `/var/ossec/etc/ossec.conf` | Client config pointing to Kali, audit localfile, active-response |
| `/etc/audit/rules.d/99-wazuh-lab.rules` | 4 audit keys for post-compromise monitoring |
| `/etc/audit/auditd.conf` | Default (confirming `log_file = /var/log/audit/audit.log`) |

---

## 🔧 Issues Encountered & Resolved

| # | Issue | Resolution |
|---|-------|-----------|
| 1 | `debian` not in sudoers | Switched to `su -` as root |
| 2 | DNS broken (`172.20.0.2` unreachable) | Added NAT adapter |
| 3 | Host-Only DHCP not responding | Abandoned, used Tailscale |
| 4 | Tailscale logged out | `tailscale up` on both, same account |
| 5 | Wazuh GPG key missing on Debian | Re-imported key; agent already installed |
| 6 | Rule 5763 not firing with invalid user | Used real user + wrong password |
| 7 | `ossec.conf` had two root elements | Merged into one via `sed '192d;190d'` |
| 8 | Missing `<ossec_config>` opening tag | Re-added manually |
| 9 | Agent not reading `audit.log` | Fixed by merging config blocks |
| 10 | No custom rules → audit events silent | Created `/var/ossec/etc/rules/local_rules.xml` |

---

## 🏆 What You Built

A **production-grade SIEM/SOC home lab**:

1. **Wazuh stack** (manager + indexer + dashboard + filebeat) on Kali
2. **Agent** on Debian, encrypted via Tailscale
3. **auditd** with 4 custom audit keys
4. **8 detection rules** (4 built-in + 4 custom) mapped to MITRE ATT&CK
5. **Active Response** with iptables-based IP blocking
6. **Dashboard** accessible from any Tailscale device at `https://100.68.38.91`
7. **Full pipeline**: SSH attack → detect → alert → block → investigate

---

## 🚀 Suggested Next Steps (Optional)

1. **Active Response for custom rules** — kill the offending process on 100201/100301/100501
2. **Slack/Telegram/Email notifications** for level ≥ 12 alerts
3. **Shuffle + TheHive** — auto-create SOC cases from high-severity alerts
4. **Dashboard widgets** — custom threat hunting views
5. **FIM (syscheck)** for real-time file monitoring of `/etc/cron.d`, `~/.ssh/authorized_keys`
6. **Additional detections** — SSH key tampering, cron persistence, kernel modules, container escapes
7. **Backup the working configs**:
   ```bash
   [KALI] sudo cp /var/ossec/etc/rules/local_rules.xml /var/ossec/etc/rules/local_rules.xml.working
   [DEBIAN] cp /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.working
   [DEBIAN] cp /etc/audit/rules.d/99-wazuh-lab.rules /etc/audit/rules.d/99-wazuh-lab.rules.working
   ```

---

**Session outcome:** ✅ The entire workflow from your original diagram is now live, tested, and verified with real events. You have a functional SOC lab you can extend, break, and rebuild as you learn. 🎉
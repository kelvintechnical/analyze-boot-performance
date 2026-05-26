# Lab: Analyze Boot Performance with `systemd-analyze`

- **Series:** linux-ops-mastery — RHCSA Log Management
- **Subjects covered:** systemd boot sequence, `systemd-analyze time` (kernel vs userspace vs initrd timing), `systemd-analyze blame` (per-unit start cost), `systemd-analyze critical-chain` (dependency-aware critical path), `systemd-analyze plot` (SVG timeline), targeted unit disable with safe revert, building a one-paragraph boot performance report from real data
- **Career arcs covered:** RHCSA (EX200 service and boot tuning tasks), RHCE (Ansible role drift on slow units), SRE (boot-time SLOs and incident triage on instance fleets), DevOps (CI VM image trimming for faster pipelines), AI/MLOps (GPU/training node cold-start latency)
- **Prerequisite:** A RHEL 9 (or RHEL-compatible) VM you can reboot, root or `sudo`, basic systemd vocabulary (`unit`, `target`, `service`)
- **Time Estimate:** 30 to 45 minutes
- **Difficulty arc:** Task 1 foundation `time` · Task 2–3 `blame` and `critical-chain` core split · Task 4 `plot` visual · Task 5 targeted disable + safe revert · Task 6 capstone report + cleanup

---

## Objective

Stop guessing why your VM "feels slow on boot." By the end of this lab you can quantify boot time in three independent ways, name the unit that is costing you the most seconds, follow the dependency chain that holds up `multi-user.target`, and produce an SVG timeline you can drop into a ticket. You will also disable one known-slow unit, prove the saving with a reboot, and revert the change safely.

The pattern you build here — `time → blame → critical-chain → plot → targeted fix → measure again` — is the same loop SREs run against an entire fleet during a "boots are taking 90 seconds, find out why" incident.

*The capstone is the engineer-realistic prompt: "Capture current boot timing on this RHEL 9 host, identify the slowest unit on the critical path, write a one-paragraph performance report citing real numbers, and leave the system in its original state."*

> **Lab safety note:** Task 5 disables a non-critical unit (`NetworkManager-wait-online.service`) and reboots. Run this on a **lab VM**, not a production host, and confirm you can reach the console before you reboot in case networking needs help coming back. Task 6 cleans up every artifact and re-enables the unit.

---

## Concept: Boot Time Is Three Numbers, Not One

When systemd reports "Startup finished," it is summing three independent phases. If you only watch the final number, you cannot tell whether your firmware is slow, your initrd is bloated, or one userspace service is blocking everything else.

```
   ┌────────────────────────────────────────────────────────────────────┐
   │  Power on                                                          │
   │     │                                                              │
   │     ▼                                                              │
   │  Firmware  ──►  Bootloader  ──►  Kernel  ──►  initrd  ──►  userspace
   │     │              │               │            │            │     │
   │     │              │               │            │            │     │
   │     └── firmware ──┘               │            │            │     │
   │                                    └─ kernel ───┘            │     │
   │                                                 └─ initrd ───┘     │
   │                                                                    │
   │  systemd-analyze time reports:                                     │
   │     Startup finished in X (firmware) + Y (loader) +                │
   │       Z (kernel) + W (initrd) + V (userspace) = TOTAL              │
   │                                                                    │
   │  systemd-analyze blame  → per-unit cost in userspace               │
   │  systemd-analyze critical-chain → dependency path that gates target│
   │  systemd-analyze plot   → SVG of the whole timeline                │
   └────────────────────────────────────────────────────────────────────┘
```

Each tool answers a different question. `time` answers *"how long?"* `blame` answers *"which unit ate the seconds?"* `critical-chain` answers *"which units were actually on the critical path (vs running in parallel and being loud)?"* `plot` answers *"show me, visually, what overlapped with what."*

> **Why this matters:** A unit can spend 12 seconds in `blame` and still not be your problem — if it ran in parallel with the chain that gated `multi-user.target`, fixing it saves nothing. `blame` is loud, `critical-chain` is honest. Senior engineers read both before they touch a unit file.

---

## 📜 Why `systemd-analyze` Exists — The Story

Before systemd, RHEL booted with **SysV init**: a serial chain of `/etc/rc.d/init.d/*` shell scripts run one after another by `rc`. Boot was slow by construction — each script blocked the next — and the only "profiling" available was sticking `date` calls into the scripts. Upstart (Ubuntu, 2006) introduced event-driven start, but timing visibility stayed primitive.

When **Lennart Poettering and Kay Sievers** introduced systemd in 2010, parallel unit startup was a core selling point. Almost immediately people asked: *if everything starts in parallel, how do I know what is actually slow?* The answer arrived in **systemd v38 (mid-2012)** as the `systemd-analyze` binary, initially with just `time` and `blame`. `critical-chain` followed shortly after, once the team realized `blame` numbers without dependency context were misleading enough to send people optimizing the wrong units.

`systemd-analyze plot` emerged as the visual companion — render the whole boot as an SVG timeline so you can *see* which units overlapped, which were waited on, and where the gaps were. Later subcommands (`dump`, `dot`, `verify`, `security`, `cat-config`, `condition`, `calendar`) extended the tool from boot tracing into general systemd diagnostics.

On modern RHEL 9, `systemd-analyze` is part of the base `systemd` package — it is always available, requires no extra install, and reads its data from the journal and from systemd's in-memory state. You do not pay for it; you simply have to know it is there.

> **The point of the story:** `systemd-analyze` exists because parallel boot **hid** the slow unit. The tool turns the parallel timeline back into something a human can reason about — and it has been the canonical way to diagnose slow boots on RHEL since RHEL 7.

---

## 👪 The `systemd-analyze` Family — Who Lives There

`systemd-analyze` is a single binary with a family of subcommands. The four you will use in this lab live at the top, and a handful of supporting subcommands round out the toolbox.

### Boot-timing subcommands (this lab's core)

| Subcommand | What it reports | Typical pairing |
|---|---|---|
| `systemd-analyze time` | Total boot split into firmware / loader / kernel / initrd / userspace | First command of every triage |
| `systemd-analyze blame` | Per-unit activation duration, sorted slowest first | After `time` says "userspace is the problem" |
| `systemd-analyze critical-chain` | Dependency-walked path to `multi-user.target` with cumulative timestamps | Before you disable anything |
| `systemd-analyze plot > boot.svg` | Full SVG timeline of every unit's activation window | Tickets, postmortems, screenshots |

### Supporting subcommands (good to recognize)

| Subcommand | What it reports |
|---|---|
| `systemd-analyze dump` | Full in-memory dump of every unit's state (very large) |
| `systemd-analyze dot` | Dependency graph as Graphviz DOT |
| `systemd-analyze verify UNIT` | Parse-check a unit file before enabling it |
| `systemd-analyze security UNIT` | Score a service's sandboxing exposure |
| `systemd-analyze cat-config foo.conf` | Merged view of drop-ins for a config file |
| `systemd-analyze calendar 'Mon *-*-* 02:00'` | Validate a `OnCalendar=` expression |
| `systemd-analyze condition '...'` | Test `Condition*=` expressions |

### Companion verification commands

| Command | What it proves |
|---|---|
| `systemctl list-units --type=service --state=running` | What is actually up right now |
| `journalctl -b -p err` | Errors during the most recent boot |
| `systemctl is-enabled UNIT` | Whether a unit will auto-start next boot |
| `systemctl status UNIT` | Activation result and last log lines for one unit |

> **The point of the family tree:** `time`, `blame`, `critical-chain`, and `plot` are four lenses on the same dataset. Use all four — never just one — before you change a unit's enabled state.

---

## 🔬 The Anatomy of `systemd-analyze blame` — In One Diagram

```
$ systemd-analyze blame
12.483s NetworkManager-wait-online.service
 4.217s kdump.service
 3.802s dnf-makecache.service
 2.911s systemd-udev-settle.service
 1.402s firewalld.service
   ...
  │      │
  │      └─ Unit name (.service, .mount, .target, .socket, etc.)
  └─ Time spent in the "activating" state for THIS unit, on the most recent boot

What the kernel and systemd actually measured:
  1. systemd records two timestamps per unit:
       - InactiveExitTimestamp  (left "inactive")
       - ActiveEnterTimestamp   (became "active")
  2. blame = ActiveEnterTimestamp − InactiveExitTimestamp.
  3. Output is sorted descending by that delta.

Important caveat:
  - A unit can be "slow" in blame and still NOT be on the critical path.
  - blame does NOT account for whether other units waited on this one.
  - For that, use `critical-chain`.
```

> **Reading rule:** `blame` shows **wall-clock cost per unit**, not **critical-path cost**. Always cross-check the top of `blame` against `critical-chain` before deciding what to disable.

---

## 📚 `systemd-analyze` Reference Table

| Goal | Command | Notes |
|---|---|---|
| Total boot time (split by phase) | `systemd-analyze time` | First command of any boot triage |
| Per-unit cost, slowest first | `systemd-analyze blame` | Pipe to `head` for top 10 |
| Dependency-aware critical path | `systemd-analyze critical-chain` | Defaults to `default.target` (usually `multi-user.target`) |
| Critical chain ending at one unit | `systemd-analyze critical-chain UNIT` | E.g. `sshd.service` |
| Render boot as SVG | `systemd-analyze plot > /tmp/boot.svg` | Open in browser or image viewer |
| List slowest 10 units | `systemd-analyze blame \| head -n 10` | Standard quick view |
| Identify boot since last reboot only | `systemd-analyze time` | Always reports the most recent boot |
| Verify a unit file before enable | `systemd-analyze verify ./my.service` | Catches `[Install]` typos early |
| See unit dependency graph | `systemd-analyze dot \| head` | Pipe to `dot -Tsvg` for image |

> **Rule one of boot triage:** `time` first, `blame` second, `critical-chain` third. Skipping straight to `blame` is the single most common cause of "I disabled the wrong unit."

---

## 🎯 Career Pathway Sidebar

| Level | Why this lab matters |
|---|---|
| **RHCSA candidate** | EX200 service-tuning tasks may ask you to identify and disable a slow boot unit. `systemd-analyze blame` + `systemctl disable` is the answer pattern. |
| **RHCE candidate** | Ansible role drift can re-enable units you turned off. Knowing how to measure boot after each play is how you prove the role still meets the budget. |
| **SRE / Platform** | Boot-time SLOs ("instances reach `Ready` within 60 seconds") live or die by `critical-chain`. Fleet-wide boot regressions show up here first. |
| **DevOps** | Faster CI = cheaper CI. Trimming `cloud-init`, `NetworkManager-wait-online`, and `dnf-makecache` off CI images is a high-ROI optimization driven by this tool. |
| **AI / MLOps** | GPU training nodes that autoscale are billed from power-on to `Ready`. Every second of boot you trim is real money on H100 fleets. |

---

## 🔧 The 6 Tasks

> Six exam-realistic phases that build the **time → blame → critical-chain → plot → fix → measure** habit.

---

### Task 1 — Set up the sandbox and read total boot time with `systemd-analyze time`

**Purpose:** Build a small scratch directory for artifacts, confirm `systemd-analyze` is available, then capture the high-level boot timing for the **current** boot.

```bash
sudo -i
mkdir -p /root/boot-lab && cd /root/boot-lab

which systemd-analyze
systemd-analyze --version | head -n 1

systemd-analyze time | tee 01-time.txt
```

**Human-Readable Breakdown:** Become root for consistent permissions, create a working directory under `/root` to collect every artifact this lab produces, confirm the binary exists, then run `systemd-analyze time` and save the output to `01-time.txt`.

**Reading it left to right:** `which` proves the binary is on `PATH`. `--version` confirms you are on a modern enough systemd (RHEL 9 ships v252 or newer). `systemd-analyze time` always reports the **most recent boot** — there is no `-b N` flag here; if you need a prior boot, you read the journal. `tee` writes to a file and the screen at once so you can save the artifact without losing visibility.

**The story:** This single line is the answer to *"how long does this VM take to boot?"* The breakdown into firmware / loader / kernel / initrd / userspace tells you which **layer** to dig into. If the total is 8 seconds and userspace is 7.5 of them, you skip kernel tuning and go straight to `blame`.

**Expected output:**

```text
/usr/bin/systemd-analyze
systemd 252 (252-32.el9_4)
Startup finished in 1.812s (kernel) + 2.345s (initrd) + 18.967s (userspace) = 23.124s
multi-user.target reached after 18.901s in userspace.
```

**Switches**

| Token | Meaning |
|---|---|
| `which CMD` | Print first matching binary on `PATH` |
| `systemd-analyze --version` | systemd version (matters: many subcommands were added over time) |
| `systemd-analyze time` | Report most-recent boot phase breakdown |
| `tee FILE` | Duplicate stdout into a file and the terminal |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `command not found: systemd-analyze` | Install `systemd` package (`dnf install systemd`) — should already be present on RHEL 9 |
| `Bootup is not yet finished` | Wait ~10 seconds after login and rerun |
| `Failed to get bus connection: Permission denied` | Run as `sudo` or in a `sudo -i` shell |
| Numbers look unbelievably small (under 1s userspace) | You are inside a container, not a real boot — `systemd-analyze` needs PID 1 to be the system manager |

---

### Task 2 — Find the slowest individual units with `systemd-analyze blame`

**Purpose:** Identify the top time-consumers in userspace, capture them to disk, and keep the top 10 for the report you will write in Task 6.

```bash
cd /root/boot-lab

systemd-analyze blame | tee 02-blame-full.txt | head -n 10 | tee 02-blame-top10.txt

wc -l 02-blame-full.txt
```

**Human-Readable Breakdown:** Run `blame`, tee the full sorted list to one file, pipe the same stream into `head -n 10` and tee the top into a second file so you have both the deep artifact and the summary for the report.

**Reading it left to right:** `systemd-analyze blame` prints every unit and its activation duration, already sorted descending. `tee 02-blame-full.txt` writes the full output. The pipe to `head -n 10` takes the top ten, and the second `tee` writes those to a smaller file. `wc -l` confirms how many units were measured.

**The story:** `blame` is the **loud list**. It is what most people show first when triaging a slow boot — but its top entry is not always the right thing to disable. A unit can take 12 seconds and still be running in parallel with the critical path. You will reconcile this with `critical-chain` in Task 3.

**Expected output:**

```text
12.483s NetworkManager-wait-online.service
 4.217s kdump.service
 3.802s dnf-makecache.service
 2.911s systemd-udev-settle.service
 1.402s firewalld.service
 1.214s sssd.service
 1.108s tuned.service
  989ms systemd-logind.service
  812ms polkit.service
  701ms systemd-journal-flush.service
142 02-blame-full.txt
```

**Switches**

| Token | Meaning |
|---|---|
| `systemd-analyze blame` | Per-unit activation duration, slowest first |
| `head -n N` | First N lines (the slowest N units) |
| `tee FILE` | Write stream to file and stdout |
| `wc -l FILE` | Count lines (units measured) |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Output is empty | Boot is not finished — wait, then rerun |
| All durations are `0ms` or microseconds | You are in a container with mostly oneshots — run on a VM |
| Top entry is your own service | Expected — you wrote a slow service; that is a feature, not a bug |
| The same unit appears twice | Socket-activated services may show both `.socket` and `.service` rows |

---

### Task 3 — Walk the dependency-aware critical path with `systemd-analyze critical-chain`

**Purpose:** Find the chain of units that actually **gated** `multi-user.target`. This is the honest list — units off this chain may be slow in `blame` but were never blocking boot.

```bash
cd /root/boot-lab

systemd-analyze critical-chain | tee 03-critical-chain.txt

systemd-analyze critical-chain sshd.service | tee 03-critical-chain-sshd.txt
```

**Human-Readable Breakdown:** Print the critical chain ending at the default target (`multi-user.target` on a typical server install), save it, then print a second chain ending specifically at `sshd.service` to demonstrate that any unit can be the target of the query.

**Reading it left to right:** `critical-chain` walks the dependency graph backwards from the target, picks the slowest predecessor at each step, and prints the chain with two timestamps per unit: when activation **started** (the `@` time) and how long the activation **took** (the `+` time). The chain shows the path that was actually on the hot path of boot.

**The story:** This is the difference between a junior and a senior triage. Juniors disable the top of `blame` and are surprised the savings did not appear. Seniors confirm the unit is on `critical-chain` first. If `NetworkManager-wait-online.service` shows up in both lists, it is a real win. If it shows up in `blame` but not `critical-chain`, you found noise.

**Expected output:**

```text
The time when unit became active or started is printed after the "@" character.
The time the unit took to start is printed after the "+" character.

multi-user.target @18.901s
└─sshd.service @18.234s +667ms
  └─sshd-keygen.target @18.230s
    └─sshd-keygen@rsa.service @17.812s +414ms
      └─basic.target @17.808s
        └─sockets.target @17.806s
          └─dbus.socket @17.804s
            └─sysinit.target @17.792s
              └─NetworkManager-wait-online.service @5.301s +12.483s
                └─NetworkManager.service @4.890s +405ms
                  └─dbus-broker.service @4.812s +71ms
                    └─basic.target @4.809s
                      └─...
sshd.service @18.234s +667ms
└─sshd-keygen.target @18.230s
  └─sshd-keygen@rsa.service @17.812s +414ms
    └─basic.target @17.808s
      └─...
```

**Switches**

| Token | Meaning |
|---|---|
| `systemd-analyze critical-chain` | Critical path to `default.target` |
| `systemd-analyze critical-chain UNIT` | Critical path ending at `UNIT` |
| `@Ns` | Absolute time (from boot) the unit became active |
| `+Ns` | Activation duration of this unit |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `default.target` is `graphical.target` | Expected on desktop installs — chain just ends one target higher |
| Chain stops at a `.target` with no `+` | Targets are passive — they have no activation cost, only ordering |
| `sshd.service` not on the default chain | OK — it is not strictly required for `multi-user.target`; the chain still resolves |
| Numbers contradict `time` | They should not; if so, you are looking at a different boot's journal — `systemd-analyze` always reports the current boot |

---

### Task 4 — Render the full timeline as SVG with `systemd-analyze plot`

**Purpose:** Produce a self-contained `boot.svg` you can attach to a ticket, screenshot for a postmortem, or open in any browser to *see* what overlapped with what.

```bash
cd /root/boot-lab

systemd-analyze plot > 04-boot.svg

ls -lh 04-boot.svg
file 04-boot.svg
head -n 5 04-boot.svg
grep -c '<rect' 04-boot.svg
```

**Human-Readable Breakdown:** Redirect `plot`'s stdout into an SVG file, confirm the file is non-empty and is actual SVG, peek at the XML header, and count `<rect>` elements as a quick proxy for "how many units are drawn on the timeline."

**Reading it left to right:** `>` captures FD 1; `plot` writes SVG XML to stdout, so the redirect is the entire capture. `ls -lh` shows size in human units. `file` inspects magic bytes and prints the detected type. `head` shows the SVG declaration. `grep -c '<rect'` counts rectangle elements — each unit's activation window is drawn as a rectangle, so this approximates unit count on the chart.

**The story:** This SVG is the single most communicative artifact of the whole lab. Drop it into a Jira ticket and a coworker who has never seen `blame` can immediately spot the giant horizontal bar for `NetworkManager-wait-online.service`. Engineers who hate text walls love the timeline.

**Expected output:**

```text
-rw-r--r--. 1 root root 412K Jan 14 09:33 04-boot.svg
04-boot.svg: SVG Scalable Vector Graphics image
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<!-- generated by systemd-analyze -->
<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink"
     width="1980" height="3142" version="1.1">
  <defs>
142
```

**Switches**

| Token | Meaning |
|---|---|
| `systemd-analyze plot` | Emit SVG of full boot timeline on stdout |
| `> FILE.svg` | Capture stdout to file |
| `ls -lh` | Long listing with human-readable size |
| `file FILE` | Detect file type from contents |
| `grep -c PATTERN` | Count matching lines |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| File is 0 bytes | You ran `plot` without `>` and it scrolled past you — redirect to a file |
| `file` reports `ASCII text` | Likely truncated — rerun and check exit code |
| Browser shows blank page | Open via local file path; some browsers block file:// SVG scripts — use an image viewer instead |
| Output looks compressed/binary | You are on a system that supports `systemd-analyze plot --format=png` — stick to default SVG for this lab |

---

### Task 5 — Disable one known-slow unit (with a safe revert), then re-measure

**Purpose:** Pick a unit that is **both** in the top of `blame` **and** on the critical chain, mask it, reboot, measure again, then immediately revert. This is the exact loop a senior engineer runs once they have confirmed a candidate.

```bash
cd /root/boot-lab

systemctl is-enabled NetworkManager-wait-online.service
systemctl status NetworkManager-wait-online.service --no-pager | head -n 5

systemctl disable NetworkManager-wait-online.service
systemctl mask NetworkManager-wait-online.service

systemd-analyze time > 05-before-revert.txt
echo "About to reboot. After the VM comes back, log in and run:"
echo "  cd /root/boot-lab && systemd-analyze time | tee 05-after-disable.txt"
echo "  then continue to Task 6."
# reboot
systemctl reboot
```

After the reboot, log back in (still as root via `sudo -i`) and run:

```bash
cd /root/boot-lab
systemd-analyze time | tee 05-after-disable.txt
diff 05-before-revert.txt 05-after-disable.txt || true
```

**Human-Readable Breakdown:** Confirm the unit is currently enabled, look at its `status` to record the "before" state, disable it (do not auto-start next boot) and mask it (cannot be started even by dependency), save the pre-reboot boot timing, reboot, then on next login compare boot timing before vs after.

**Reading it left to right:** `is-enabled` answers "would systemd start this on next boot?" `disable` removes the `[Install]` symlinks. `mask` redirects the unit to `/dev/null` so even a dependency cannot bring it back. After reboot, `systemd-analyze time` reports the new boot's numbers; `diff` shows the delta in textual form.

**The story:** Masking is **stronger than disable**. `disable` only removes the static "start me at boot" arrow; another unit can still pull it in as a dependency. `mask` says "this unit does not exist anymore." Use mask when you need to be sure; use disable when you only want to break auto-start.

**Expected output (before reboot):**

```text
enabled
● NetworkManager-wait-online.service - Network Manager Wait Online
     Loaded: loaded (/usr/lib/systemd/system/NetworkManager-wait-online.service; enabled; preset: disabled)
     Active: active (exited) since Tue 2026-01-13 09:00:11 EST; 8min ago
       Docs: man:nm-online(1)
   Main PID: 1108 (code=exited, status=0/SUCCESS)
Removed "/etc/systemd/system/multi-user.target.wants/NetworkManager-wait-online.service".
Created symlink /etc/systemd/system/NetworkManager-wait-online.service → /dev/null.
About to reboot. After the VM comes back, log in and run:
  cd /root/boot-lab && systemd-analyze time | tee 05-after-disable.txt
  then continue to Task 6.
```

**Expected output (after reboot):**

```text
Startup finished in 1.798s (kernel) + 2.301s (initrd) + 6.412s (userspace) = 10.511s
multi-user.target reached after 6.388s in userspace.
2c2
< Startup finished in 1.812s (kernel) + 2.345s (initrd) + 18.967s (userspace) = 23.124s
< multi-user.target reached after 18.901s in userspace.
---
> Startup finished in 1.798s (kernel) + 2.301s (initrd) + 6.412s (userspace) = 10.511s
> multi-user.target reached after 6.388s in userspace.
```

**Switches**

| Token | Meaning |
|---|---|
| `systemctl is-enabled UNIT` | Whether `UNIT` starts on boot |
| `systemctl disable UNIT` | Remove `[Install]` symlinks |
| `systemctl mask UNIT` | Symlink unit to `/dev/null` — cannot be started by anything |
| `systemctl reboot` | Reboot the host through systemd |
| `diff A B` | Show line-level differences between two files |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| VM has no network after reboot | Expected if your image actually needed `wait-online` — proceed to Task 6 cleanup which unmasks it |
| `mask` complains the unit is static | Use `systemctl disable --now` instead |
| Boot time did not change | The unit was not on the critical chain — revisit Task 3 with the right candidate |
| `diff` shows no difference | Your VM may already have had it disabled — try a different candidate from Task 2 |
| Cannot log in after reboot | Use the hypervisor console — `systemctl unmask NetworkManager-wait-online.service && systemctl enable --now NetworkManager-wait-online.service` |

---

### Task 6 — Capstone: produce a one-paragraph boot performance report and clean up

**Task statement:** *"Using the artifacts already on disk under `/root/boot-lab`, write a one-paragraph boot performance report citing real numbers from this host. Then revert the Task 5 change so the system returns to its original state, and remove every artifact this lab created."*

**Purpose:** Combine the previous five tasks into the deliverable a manager or SRE lead actually wants — a short paragraph with numbers — then leave the system exactly as you found it.

```bash
cd /root/boot-lab

BEFORE=$(grep '^Startup finished' 05-before-revert.txt | head -n 1)
AFTER=$(grep '^Startup finished' 05-after-disable.txt  | head -n 1)
TOP=$(head -n 1 02-blame-top10.txt)
CHAIN_HEAD=$(grep -E 'NetworkManager-wait-online' 03-critical-chain.txt | head -n 1)

cat > 06-report.txt <<EOF
Boot performance report — $(hostname) — $(date -Iseconds)

Baseline boot time on this RHEL 9 host: ${BEFORE}.
The slowest single unit reported by 'systemd-analyze blame' was: ${TOP}.
That unit also appeared on the dependency-aware critical chain to multi-user.target:
  ${CHAIN_HEAD}
which confirmed it was on the hot path rather than parallel noise. After disabling and
masking NetworkManager-wait-online.service and rebooting, boot time improved to:
  ${AFTER}
A full SVG timeline of the original boot was archived at 04-boot.svg
(see 'grep -c <rect' for unit count). Recommendation: keep wait-online disabled on this
image profile, and re-measure with 'systemd-analyze time' on every base-image rebuild.
EOF

cat 06-report.txt
```

**Human-Readable Breakdown:** Extract the key numbers from the files Tasks 1–5 produced, build a heredoc with those values interpolated, write the report to `06-report.txt`, and print it. The report uses the host's real hostname and an ISO-8601 timestamp.

**Layer stack you built:**

```text
06-report.txt              <- the deliverable a reader will actually consume
  ├── 01-time.txt           <- total + per-phase numbers
  ├── 02-blame-top10.txt    <- "who took the seconds"
  ├── 03-critical-chain.txt <- "which were on the hot path"
  ├── 04-boot.svg           <- the visual timeline
  └── 05-{before,after}.txt <- pre/post change measurement
```

**The story:** Reports written from real numbers earn trust. A vague *"boots feel slow, I think it's the network"* gets ignored; a paragraph that quotes `Startup finished in 23.124s` and `→ 10.511s` after a named change gets approved. This task is the entire reason the previous five exist.

**Expected verification output:**

```text
Boot performance report — rhel9-lab01 — 2026-01-13T09:42:11-05:00

Baseline boot time on this RHEL 9 host: Startup finished in 1.812s (kernel) + 2.345s (initrd) + 18.967s (userspace) = 23.124s.
The slowest single unit reported by 'systemd-analyze blame' was: 12.483s NetworkManager-wait-online.service.
That unit also appeared on the dependency-aware critical chain to multi-user.target:
                └─NetworkManager-wait-online.service @5.301s +12.483s
which confirmed it was on the hot path rather than parallel noise. After disabling and
masking NetworkManager-wait-online.service and rebooting, boot time improved to:
  Startup finished in 1.798s (kernel) + 2.301s (initrd) + 6.412s (userspace) = 10.511s
A full SVG timeline of the original boot was archived at 04-boot.svg
(see 'grep -c <rect' for unit count). Recommendation: keep wait-online disabled on this
image profile, and re-measure with 'systemd-analyze time' on every base-image rebuild.
```

**Cleanup**

```bash
systemctl unmask NetworkManager-wait-online.service
systemctl enable NetworkManager-wait-online.service
systemctl is-enabled NetworkManager-wait-online.service

cd /root
rm -rf /root/boot-lab
ls -ld /root/boot-lab 2>&1 | head -n 1

exit
```

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `06-report.txt` contains empty fields | One of `01–05` files is missing or empty — rerun the matching task |
| `systemctl unmask` says "not masked" | You already unmasked it earlier — proceed to `enable` |
| `rm -rf` complains about open files | `cd` out of `/root/boot-lab` first, then retry |
| Report has wrong hostname | You ran the heredoc through a different shell — rerun in the same shell where `$BEFORE`, `$AFTER`, `$TOP`, `$CHAIN_HEAD` were set |
| Network still fails after unmask | Confirm with `systemctl status NetworkManager.service`; `wait-online` is not required for NM itself, only for ordering |

---

## 🔍 Boot Performance Decision Guide

```
Boot feels slow — where do you look first?
  │
  ├── "I have no idea how slow it actually is"
  │       └── ✅ systemd-analyze time
  │
  ├── "Total is high, userspace dominates"
  │       └── ✅ systemd-analyze blame | head -n 10
  │
  ├── "Top of blame looks suspicious — is it really blocking?"
  │       └── ✅ systemd-analyze critical-chain
  │             (only act on units that appear in BOTH)
  │
  ├── "I need to show somebody else what is happening"
  │       └── ✅ systemd-analyze plot > boot.svg
  │
  ├── "I have a candidate — what is the safe way to remove it?"
  │       └── ✅ systemctl disable && systemctl mask
  │             then reboot and re-measure
  │
  └── "I broke something — get back to normal"
          └── ✅ systemctl unmask && systemctl enable
```

---

## ✅ Lab Checklist (6 Tasks)

- [ ] 01 Set up `/root/boot-lab` and capture `systemd-analyze time`
- [ ] 02 Save full `blame` and the top 10 slowest units
- [ ] 03 Save `critical-chain` for default target and for `sshd.service`
- [ ] 04 Render `boot.svg` with `systemd-analyze plot` and verify it is real SVG
- [ ] 05 Disable + mask a known-slow unit, reboot, and diff the before/after
- [ ] 06 Generate `06-report.txt` from the artifacts, then unmask/re-enable and remove `/root/boot-lab`

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Acting on top of `blame` without `critical-chain` | Disabling units saves nothing | Check both — disable only if it appears in both |
| Confusing `disable` and `mask` | Unit comes back via dependency | Use `mask` to be certain, `disable` to remove auto-start only |
| Running inside a container | `systemd-analyze time` reports nonsense | Run on a real VM where systemd is PID 1 |
| Reading the wrong boot | Numbers do not match recent change | `systemd-analyze` always reports the current boot — reboot before re-measuring |
| Forgetting `> file.svg` for `plot` | Terminal floods with XML | Always redirect `plot` to a file |
| Leaving the unit masked after the lab | Network or other services degraded | Task 6 cleanup unmasks and re-enables |
| Comparing across kernel versions | Apparent regression is actually a different kernel | Capture kernel with `uname -r` next to each measurement |
| Assuming firmware time is editable in the OS | Frustration tuning kernel for no gain | Firmware time is the BIOS/UEFI — out of OS scope |
| Quoting boot times to two decimals | False precision | Boot timing varies a few hundred ms run to run; round to seconds in reports |

---

## 🎯 Career & Interview Strategy

**RHCSA candidate**
- Memorize the four subcommands: `time`, `blame`, `critical-chain`, `plot`. If an exam task says "make this host boot faster" or "find the slowest unit," that is your toolbox.

**RHCE candidate**
- Wrap the measure step in an Ansible role that gates on `systemd-analyze time` and fails the play if total userspace exceeds a budget. `command:` + `failed_when:` is the pattern.

**SRE / Platform interview**
- Be ready to explain why `blame` and `critical-chain` can disagree. The expected answer involves parallel activation and dependency ordering.

**DevOps**
- CI base images live and die by boot time. Disable `NetworkManager-wait-online`, `dnf-makecache.timer` (where safe), and `kdump` (for CI only) and quote the second-savings in your PR description.

**AI / MLOps**
- Cold-start latency on GPU autoscaling is billed time. Run this lab once per base AMI and keep a budget in the image-build pipeline.

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| Lab 70 — `systemctl` Basics | Enable / disable / mask vocabulary used in Task 5 |
| Lab 72 — Editing Unit Files | Customize a slow unit instead of disabling it |
| Lab 80 — `journalctl` for Boot Errors | Pair with `journalctl -b -p err` when a unit times out |
| Lab 02 — Stderr Redirection | Why `systemd-analyze plot > boot.svg` works (FD 1 capture) |
| Lab — Static IPv4 with `nmcli` | Counterpart to Task 5's `NetworkManager-wait-online` discussion |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)

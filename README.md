<div align="center">

<a href="https://endure.digital">
  <img src="https://raw.githubusercontent.com/iendure/iendure/refs/heads/main/logo.svg" alt="ZWAP Logo — Interactive Linux Swap Activation Tool" width="200" />
</a>

# ZWAP

### *Interactive Swap Activation for Linux — Pick, Activate, Validate.*

**A Lightweight Bash Utility That Detects All Swap Partitions on Your System, Lets You Choose an Inactive One with `fzf`, Activates It Securely via `swapon`, and Confirms the Result — No Manual UUID Hunting, No Guesswork.**

[![Author](https://img.shields.io/badge/Author-ENDURE%20(%40iendure)-00e0af?style=for-the-badge)](https://github.com/iendure)
[![Website](https://img.shields.io/badge/Garden-endure.digital-111317?style=for-the-badge)](https://endure.digital)
[![Instagram](https://img.shields.io/badge/Instagram-%40endure.digital-E4405F?style=for-the-badge&logo=instagram)](https://www.instagram.com/endure.digital/)
[![Facebook](https://img.shields.io/badge/Facebook-endure.digital-1877F2?style=for-the-badge&logo=facebook)](https://www.facebook.com/endure.digital/)
[![YouTube](https://img.shields.io/badge/YouTube-%40endure.digital-FF0000?style=for-the-badge&logo=youtube)](https://www.youtube.com/@endure.digital/)
[![X](https://img.shields.io/badge/X-%40endure__digital-0a1929?style=for-the-badge&logo=x)](https://x.com/endure_digital)

`#linux` `#swap` `#bash` `#sysadmin` `#fzf` `#swapon` `#system-administration` `#devops-tools` `#shell-script` `#endure` `#zwap`

</div>

![ENDURE LeVault Project](https://github.com/iendure/zwap/blob/main/og-image.jpg?raw=true)

## Executive Summary & Quick Start {#executive-summary}

> Zwap is a Bash script that lists every swap partition, lets you pick an inactive one via `fzf`, activates it with `swapon`, and validates the result.

Managing swap partitions on a Linux workstation or VPS often means digging through `lsblk -o UUID,FSTYPE` output, cross-referencing `/proc/swaps`, and manually running `sudo swapon /dev/disk/by-uuid/<uuid>` — a multi-step ritual that invites typos and stale UUIDs. **Zwap** compresses that workflow into a single interactive command: it detects every swap partition on the system, marks the active and inactive ones, opens an `fzf` picker for the inactive set, activates the selected partition via `swapon`, and verifies the mount in one pass.

### Quick Commands {#quick-commands}

> Copy-paste commands to validate dependencies, make Zwap executable, run the interactive picker, and confirm active swap.

1. **Check required dependencies (Arch Linux / Debian / Ubuntu / Fedora):**

~~~bash
command -v lsblk swapon fzf awk sudo
sudo pacman -S --needed util-linux fzf gawk sudo   # Arch
# sudo apt install util-linux fzf gawk sudo        # Debian/Ubuntu
# sudo dnf install util-linux fzf gawk sudo        # Fedora
~~~

2. **Make the script executable and run it:**

~~~bash
chmod +x zwap
./zwap
~~~

3. **Verify active swap after activation:**

~~~bash
swapon --show
cat /proc/swaps
~~~

## Table of Contents {#table-of-contents}

> Navigation map across Zwap's architecture, detection logic, interactive selection, activation flow, script variants, security model, and ENDURE ecosystem links.

<details>
<summary><strong>Expand Full Documentation Index</strong></summary>

* [Executive Summary & Quick Start](#executive-summary)
* [Why Zwap Exists — The Problem It Solves](#why-zwap)
* [How Zwap Works — Architecture & Flow](#architecture)
* [Dependencies & Compatibility](#dependencies)
* [Installation & Setup](#installation)
* [Interactive Selection with `fzf`](#fzf-selection)
* [Activation Flow & Final Validation](#activation-flow)
* [Script Variants Explained (`zwap`, `zwap.mount`, `zwap.partition.activate`)](#script-variants)
* [Security Model & `sudo` Usage](#security-model)
* [Configuration & Customization](#configuration)
* [Real-World Use Cases](#use-cases)
* [Troubleshooting & Operational Diagnostics](#troubleshooting)
* [Frequently Asked Questions (FAQ)](#faq)
* [SEO, GEO & ENDURE Ecosystem Links](#seo-geo-ecosystem)
* [Contributing & Publishing under `@iendure`](#contributing)
* [Explore, Read, Build & Connect with ENDURE (`@iendure`)](#endure-editorial-closing)

</details>

## Why Zwap Exists — The Problem It Solves {#why-zwap}

> Manually activating a swap partition is error-prone. Zwap removes UUID hunting, `/proc/swaps` inspection, and `swapon` typos with a single interactive command.

Swap partitions on Linux are persistent on disk but **not automatically reactivated** after certain events: kernel upgrades that regenerate boot entries, dual-boot sessions where another OS touched the partition table, container hosts with manually partitioned disks, or VPS instances restored from snapshots. Reactivating them safely requires knowing which UUID belongs to which partition, whether it is already in use, and — critically — that `swapon` targets the correct device.

Zwap handles the entire sequence in a controlled Bash script:

| Step | What Zwap Does | Manual Equivalent |
| :--- | :--- | :--- |
| 1 | Detects every swap partition via `lsblk -nr -o UUID,FSTYPE` | `lsblk -o UUID,FSTYPE` + visual scan |
| 2 | Reads active swaps from `/proc/swaps` and maps them to UUIDs | `awk 'NR>1 {print $1}' /proc/swaps` + `lsblk -no UUID` |
| 3 | Marks each partition `● active` or `○ inactive` | Mental bookkeeping |
| 4 | Opens an `fzf` interactive picker limited to inactive swaps | Manual UUID copy |
| 5 | Calls `sudo swapon /dev/disk/by-uuid/<uuid>` with the selected device | `sudo swapon /dev/disk/by-uuid/…` |
| 6 | Confirms activation via `swapon --show` | Re-run `swapon --show` and eyeball |

The result: fewer typos, fewer stale UUIDs, and a repeatable activation path you can audit line by line.

## How Zwap Works — Architecture & Flow {#architecture}

> Zwap runs in six deterministic stages — dependency check, detection, state mapping, interactive selection, activation, validation — with colored terminal output at every step.

~~~text
+------------------------------------------------------------------+
|                        ZWAP EXECUTION FLOW                       |
|                                                                  |
|  [1] Dependency check   lsblk, swapon, fzf, awk, sudo           |
|           │                                                      |
|           ▼                                                      |
|  [2] Detection          lsblk -nr -o UUID,FSTYPE                |
|                         └─ filter FSTYPE == "swap"               |
|           │                                                      |
|           ▼                                                      |
|  [3] State mapping      /proc/swaps → lsblk → UUID list          |
|                         └─ mark active vs. inactive              |
|           │                                                      |
|           ▼                                                      |
|  [4] fzf picker         only inactive swaps shown                |
|                         └─ UUID ▶ selection prompt              |
|           │                                                      |
|           ▼                                                      |
|  [5] Activation         sudo swapon /dev/disk/by-uuid/<uuid>     |
|                         └─ single privileged operation           |
|           │                                                      |
|           ▼                                                      |
|  [6] Validation         swapon --show | grep <device>            |
|                         └─ ✔ active confirmed                    |
+------------------------------------------------------------------+
~~~

Each stage prints a labeled banner (`▶`, `✔`, `ℹ`, `✖`) so terminal output reads like a guided checklist rather than raw command spew. Colors are ANSI escape codes with `\e[1m` bold and `\e[31m`–`\e[34m` accents — no external color library required.

### Detection Logic in Detail {#detection-logic}

> Zwap finds every swap partition by filtering `lsblk` output on `FSTYPE == "swap"` and skipping empty UUIDs.

~~~bash
mapfile -t ALL_SWAPS < <(
  lsblk -nr -o UUID,FSTYPE | awk '$2=="swap" && $1!="" {print $1}'
)
~~~

`lsblk -nr` produces one line per block device with no header and no tree formatting — ideal for `awk` field parsing. The filter keeps only rows where field 2 is `swap` and field 1 (UUID) is not empty, guaranteeing that `/dev/disk/by-uuid/<uuid>` will resolve at activation time.

If no swap partitions exist at all, Zwap exits with a clear error rather than opening an empty picker.

### Active vs. Inactive Mapping {#active-inactive-mapping}

> Zwap cross-references `/proc/swaps` device paths back to UUIDs to determine which partitions are already in use.

~~~bash
mapfile -t ACTIVE_SWAPS < <(
  awk 'NR>1 {print $1}' /proc/swaps \
  | xargs -r lsblk -no UUID \
  | grep -v '^$'
)
~~~

`/proc/swaps` lists active swap devices by kernel path (e.g. `/dev/sda2`, `/dev/nvme0n1p3`), not by UUID. Piping each path through `lsblk -no UUID` translates them into the same UUID space as `ALL_SWAPS`, so the comparison in the state-mapping loop is apples-to-apples. Empty lines from already-removed devices are stripped with `grep -v '^$'`.

## Dependencies & Compatibility {#dependencies}

> Zwap requires `lsblk`, `swapon`, `fzf`, `awk`, and `sudo` — all standard on modern Linux distributions. No Python, Node, or external package manager.

| Dependency | Source | Purpose |
| :--- | :--- | :--- |
| `lsblk` | `util-linux` | Enumerate block devices, UUIDs, and filesystem types |
| `swapon` / `swapoff` | `util-linux` | Activate and inspect swap partitions |
| `fzf` | distro repo / GitHub | Interactive terminal fuzzy finder for selection |
| `awk` | `gawk` / `mawk` / `busybox` | Field filtering on `lsblk` and `/proc/swaps` output |
| `sudo` | distro repo | Elevate only the final `swapon` call |

### Tested Distributions {#tested-distros}

> Zwap has been used on Arch Linux and standard Debian/Ubuntu/Fedora servers. Any Linux with `util-linux` and `fzf` should work.

| Distribution | Status | Notes |
| :--- | :--- | :--- |
| Arch Linux | ✅ Primary | The author's daily environment since 2018 |
| Debian / Ubuntu | ✅ Tested | `apt install util-linux fzf gawk sudo` |
| Fedora / RHEL | ✅ Tested | `dnf install util-linux fzf gawk sudo` |
| Alpine / BusyBox | ⚠️ Partial | `fzf` and `gawk` availability varies; `busybox awk` may need swapping |
| macOS | ❌ Not targeted | `swapon` semantics differ; use `diskutil` instead |

## Installation & Setup {#installation}

> Clone, make executable, and run. Zwap is a single Bash file with no build step or runtime dependencies beyond `util-linux`, `fzf`, and `sudo`.

### 1. Clone the Repository {#clone-repo}

~~~bash
git clone https://github.com/iendure/zwap.git
cd zwap
chmod +x zwap zwap.mount zwap.partition.activate
~~~

### 2. Install Dependencies per Distribution {#install-deps}

~~~bash
# Arch Linux
sudo pacman -S --needed util-linux fzf gawk sudo

# Debian / Ubuntu
sudo apt update && sudo apt install -y util-linux fzf gawk sudo

# Fedora
sudo dnf install -y util-linux fzf gawk sudo
~~~

### 3. Optional — Install to `$PATH` {#install-path}

> Install Zwap as a system command so it is available from any directory.

~~~bash
sudo install -m 0755 zwap /usr/local/bin/zwap
~~~

After that, `zwap` works from anywhere. If you prefer a per-user install without `sudo`, drop the script into `~/.local/bin/zwap` and ensure `~/.local/bin` is on your `$PATH`.

## Interactive Selection with `fzf` {#fzf-selection}

> Zwap narrows the picker to inactive swaps only, so you cannot accidentally re-activate a device already in use.

~~~bash
SELECTED_UUID=$(printf '%s\n' "${INACTIVE_SWAPS[@]}" | \
  fzf --border \
      --prompt="UUID ▶ " \
      --header="Swaps NO activas")
~~~

The `fzf` prompt is scoped to `INACTIVE_SWAPS` only — a deliberate design choice that prevents redundant `swapon` calls on an already-active device and keeps the list short on systems with many partitions. The `--border` and `--prompt` flags make the selection UI readable inside narrow terminal panes and SSH sessions, and the header line labels the list in the operator's preferred language.

Cancel the picker with `Esc` and Zwap exits cleanly with an error code — no partial state is left behind.

## Activation Flow & Final Validation {#activation-flow}

> A single `sudo swapon` call activates the chosen UUID. Zwap then checks `swapon --show` to confirm the device is live before exiting.

~~~bash
SWAP_DEV="/dev/disk/by-uuid/$SELECTED_UUID"

info "Se solicitarán privilegios solo para esta operación"
sudo swapon "$SWAP_DEV"
ok "Swap activada"

if swapon --show | grep -q "$SWAP_DEV"; then
  ok "Confirmado: la swap está activa"
else
  err "La swap no aparece como activa"
  exit 1
fi
~~~

Two design decisions are worth calling out:

1. **`sudo` is scoped to `swapon` only.** Detection, state mapping, and `fzf` selection all run unprivileged. The privileged window is a single command invocation, which makes the script easy to audit and safe to run in environments where `sudo` is logged.
2. **Validation is explicit, not implied.** `swapon` can silently no-op if a race condition removes the device between detection and activation. The `swapon --show | grep` check converts that into a hard failure with a non-zero exit code, so automation around Zwap (or a follow-up shell command) can react.

## Script Variants Explained {#script-variants}

> The repository ships three identical Bash scripts under different filenames — `zwap`, `zwap.mount`, and `zwap.partition.activate` — intended for different naming conventions and invocation contexts.

All three files contain the same logic. They exist as **aliases** so you can install whichever name fits your workflow:

| Filename | Suggested Use | Typical Invocation |
| :--- | :--- | :--- |
| `zwap` | Short default command | `zwap` |
| `zwap.mount` | Mount-adjacent naming, pairs well with `mount`/`umount` tooling | `zwap.mount` |
| `zwap.partition.activate` | Verbose, self-documenting name for systemd units or cron wrappers | `zwap.partition.activate` |

Because the contents are identical, any future fix should be applied to all three files — or, better, replaced with a symlink chain:

~~~bash
ln -sf zwap zwap.mount
ln -sf zwap zwap.partition.activate
~~~

This keeps a single source of truth while preserving the discoverable filenames.

## Security Model & `sudo` Usage {#security-model}

> Zwap follows the principle of least privilege: only the final `swapon` call is elevated, every input is validated, and the UUID is resolved through `/dev/disk/by-uuid/` rather than raw device paths.

- **Least-privilege elevation:** `sudo` wraps only `swapon` — not detection, not `fzf`, not `awk`. If `fzf` is compromised, the attack surface is limited to the picker output, not root command execution.
- **Path validation:** The selected value must be a non-empty UUID string from the enumerated list. Empty selections abort before `sudo` is invoked.
- **No `eval`, no `bash -c`:** All command substitutions are direct calls with quoted variables (`"$SWAP_DEV"`), which prevents argument injection and word-splitting surprises.
- **UUID-based resolution:** Using `/dev/disk/by-uuid/<uuid>` instead of `/dev/sdX` avoids the classic pitfall where device letters shift between boots or after disk hot-swaps.
- **Auditable output:** Every stage prints a labeled banner, so `journalctl` or terminal history shows exactly which UUID was activated and when.

## Configuration & Customization {#configuration}

> Zwap is intentionally config-free. Small edits let you change the picker header, default `fzf` flags, or output language without touching the core logic.

| Customization | Where to Edit | Example |
| :--- | :--- | :--- |
| `fzf` header text | `--header="Swaps NO activas"` | Change to `"Inactive swaps"` for English UIs |
| Picker prompt | `--prompt="UUID ▶ "` | Change to `"Select swap ▶ "` |
| `fzf` layout | Add `--height=40%` or `--reverse` | `fzf --border --height=40% --reverse` |
| Status colors | The `hdr`, `ok`, `info`, `err` helpers | Swap `\e[32m` for `\e[92m` (bright green) |
| Dependency set | The `for cmd in ...` loop | Drop `awk` if you rewrite detection in pure Bash |

## Real-World Use Cases {#use-cases}

> Concrete scenarios where Zwap saves time and prevents mistakes on real Linux systems.

### 1. Dual-Boot Workstations {#use-case-dualboot}

> Linux swap partitions on dual-boot machines sometimes get touched by Windows Fast Startup or disk maintenance. Zwap reactivates them in two keystrokes.

After a Windows update that reorders partitions or a firmware reset that drops the swap entry, `swapon --show` returns empty even though the partition is intact. Zwap detects it, lists it as inactive, and activates it via UUID — no `blkid` archaeology.

### 2. VPS Instances Restored from Snapshots {#use-case-vps}

> VPS providers occasionally fail to reactivate swap after a snapshot restore or live migration. Zwap reattaches the correct partition without manual UUID lookup.

The `zwap.partition.activate` name is useful here: wrap it in a `systemd` oneshot unit or an Ansible task named `partition.activate` for clarity in runbooks.

### 3. Container Hosts with Manually Partitioned Disks {#use-case-containers}

> Hosts that carve disk space into dedicated swap partitions need a fast re-activation path after kernel upgrades.

Use `zwap.mount` in shell aliases that also handle `mount -a`, keeping swap and mount operations under consistent naming.

### 4. Laptops with Hibernation Partitions {#use-case-hibernation}

> Swap partitions doubled as hibernation targets. Reactivating them correctly is required before `systemctl hibernate` will work.

Zwap verifies the activation with `swapon --show`, giving you a green light before attempting hibernation.

## Troubleshooting & Operational Diagnostics {#troubleshooting}

> Common failure modes and how to resolve them without re-reading the source.

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| `✖ Falta fzf` | `fzf` not installed | Install via package manager (see [Dependencies](#dependencies)) |
| `✖ No se detectaron particiones swap` | No swap partition exists, or it is a swap *file* | Create a swap partition, or use `swapon <file>` directly |
| `✖ Selección cancelada` | `Esc` pressed in `fzf` | Re-run and select a UUID |
| `✖ La swap no aparece como activa` | Device removed between detection and activation, or `swapon` failed silently | Check `dmesg` and `journalctl -xe`; verify the UUID with `lsblk -o UUID,FSTYPE` |
| Swap activates but is not persistent | `swapon` is runtime-only | Add the UUID to `/etc/fstab` with `swap` options |
| `permission denied` on `sudo swapon` | User not in `sudoers` or `wheel` group | Add via `visudo` or `usermod -aG wheel <user>` |

### Persistent Activation via `/etc/fstab` {#fstab-persistence}

> Zwap activates a swap partition for the current boot. To persist across reboots, add an `/etc/fstab` entry.

~~~bash
UUID=<your-uuid> none swap defaults 0 0
~~~

Replace `<your-uuid>` with the UUID shown by `lsblk -o UUID,FSTYPE`. Zwap does not write to `/etc/fstab` — that is a deliberate separation between one-shot activation and long-term configuration.

## Frequently Asked Questions (FAQ) {#faq}

> Answers to the questions developers and sysadmins ask most about Zwap.

**What exactly does Zwap do?**
Zwap is a Bash script that detects all swap partitions on a Linux system, lets you pick an inactive one via `fzf`, activates it with `sudo swapon`, and validates that it is live — all in a single interactive run.

**Does Zwap create or format swap partitions?**
No. Zwap only *activates* existing swap partitions. To create a swap partition, use `mkswap` and your partitioning tool of choice (`fdisk`, `parted`, `gdisk`), then let Zwap activate it.

**Can Zwap manage swap *files* instead of partitions?**
No. The detection logic filters `lsblk` on `FSTYPE == "swap"`, which is specific to block-device swap partitions. Swap files are activated with `swapon /path/to/file` directly.

**Is it safe to run Zwap on a production server?**
Yes, with normal `sudo` discipline. The only privileged operation is `swapon`, which is the same command you would run manually. Zwap does not modify `/etc/fstab`, `/etc/default/grub`, or any boot configuration.

**Why are there three scripts with identical content?**
They are aliases for different naming conventions — `zwap` for short invocations, `zwap.mount` for mount-adjacent tooling, and `zwap.partition.activate` for verbose runbooks and systemd units. Replace them with symlinks if you want a single source of truth.

**Does Zwap work on WSL or containers?**
WSL2 does not expose real swap partitions through `lsblk` in the same way; use WSL's built-in swap configuration. Containers should not manage host swap — do it on the host with Zwap.

**How does Zwap differ from `swapon -a`?**
`swapon -a` activates *every* swap entry in `/etc/fstab` without interaction. Zwap is for targeted, interactive activation of a specific partition — useful when you want to inspect state first or when `/etc/fstab` is not the source of truth.

## SEO, GEO & ENDURE Ecosystem Links {#seo-geo-ecosystem}

> Clear entity attribution, canonical links, and discoverable documentation connect Zwap with the broader ENDURE knowledge garden and social profiles.

**Zwap** is part of the open-source tooling published by **ENDURE** (`@iendure`) — the digital garden, software lab, and editorial ecosystem of **Fernando José Caicedo Albarello**. Keeping public documentation indexable while linking canonical profiles helps search engines and generative engines attribute the tool correctly.

* **Author & Creator:** ENDURE (`@iendure`) — Fernando José Caicedo Albarello
* **Knowledge Garden & Main Site:** [https://endure.digital](https://endure.digital)
* **GitHub (`@iendure`):** [https://github.com/iendure](https://github.com/iendure)
* **Instagram (`@endure.digital`):** [https://www.instagram.com/endure.digital/](https://www.instagram.com/endure.digital/)
* **Facebook (`endure.digital`):** [https://www.facebook.com/endure.digital/](https://www.facebook.com/endure.digital/)
* **YouTube (`@endure.digital`):** [https://www.youtube.com/@endure.digital/](https://www.youtube.com/@endure.digital/)
* **YouTube Subscribe (direct):** [https://www.youtube.com/channel/UCQv4j7F_mHMTt1unTHj_t9Q?sub_confirmation=1](https://www.youtube.com/channel/UCQv4j7F_mHMTt1unTHj_t9Q?sub_confirmation=1)
* **X / Twitter (`@endure_digital`):** [https://x.com/endure_digital](https://x.com/endure_digital)

`#zwap` `#endure` `#linux` `#swap` `#bash` `#sysadmin` `#devops-tools` `#fzf` `#swapon` `#self-hosted` `#open-source`

## Contributing & Publishing under `@iendure` {#contributing}

> Zwap is maintained as part of the ENDURE software lab. Contributions, issues, and pull requests are welcome under the `iendure` GitHub organization.

### Reporting Issues {#reporting-issues}

> File issues with the exact command output, distribution, and kernel version so the failure can be reproduced.

~~~bash
uname -a
lsblk -o NAME,UUID,FSTYPE,SIZE,MOUNTPOINT
cat /proc/swaps
~~~

Paste the output of those three commands (redact UUIDs if you prefer) alongside the Zwap version and the failing step banner (`▶`, `✔`, `ℹ`, or `✖`).

### Pull Request Checklist {#pr-checklist}

> Keep pull requests small, tested, and aligned with the existing style so review stays fast.

- [ ] The change runs on Arch Linux and at least one Debian-family distribution.
- [ ] All three script variants (`zwap`, `zwap.mount`, `zwap.partition.activate`) stay in sync — or are replaced with symlinks.
- [ ] No `eval`, no unquoted expansions, no new external dependencies without a justification in the PR body.
- [ ] The `hdr` / `ok` / `info` / `err` banner style is preserved.
- [ ] The change is documented in this README's [Configuration](#configuration) or [Troubleshooting](#troubleshooting) section when behavior is user-visible.

### Release & Repository Hygiene {#release-hygiene}

> Keep the repository clean, tagged, and discoverable under the `@iendure` organization.

~~~bash
# Initial release
git init
git add .
git commit -m "feat(zwap): release v1.0 interactive swap activation tool"
git branch -M main
git remote add origin https://github.com/iendure/zwap.git
git push -u origin main

# Tag the release
git tag -a v1.0.0 -m "Zwap v1.0.0 — initial public release"
git push origin v1.0.0
~~~

## Explore, Read, Build & Connect with ENDURE (`@iendure`) {#endure-editorial-closing}

> Editorial closing inviting sysadmins, developers, and curious builders to explore endure.digital, follow the lab, and connect with ENDURE.

<div align="center">

---

### Build on Your Own Terms. Read Deeply. Keep Growing with **ENDURE** (`@iendure`)

*Self-hosted clarity for sysadmins, developers, writers, and lifelong learners.*

[![Website](https://img.shields.io/badge/Visit%20Garden-endure.digital-0f172a?style=for-the-badge)](https://endure.digital)
[![GitHub](https://img.shields.io/badge/GitHub-%40iendure-111827?style=for-the-badge)](https://github.com/iendure)
[![Instagram](https://img.shields.io/badge/Instagram-%40endure.digital-E4405F?style=for-the-badge&logo=instagram)](https://www.instagram.com/endure.digital/)
[![Facebook](https://img.shields.io/badge/Facebook-endure.digital-1877F2?style=for-the-badge&logo=facebook)](https://www.facebook.com/endure.digital/)
[![YouTube](https://img.shields.io/badge/YouTube-%40endure.digital-FF0000?style=for-the-badge&logo=youtube)](https://www.youtube.com/@endure.digital/)
[![X](https://img.shields.io/badge/X-%40endure__digital-0a1929?style=for-the-badge&logo=x)](https://x.com/endure_digital)

</div>

<br/>

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Read Articles, Books &amp; Knowledge Notes</h4>
      <p>
        Explore interconnected essays, technical breakdowns, and topic hubs across languages at <a href="https://endure.digital">endure.digital</a>. Read at your own pace, follow ideas across verticals, and connect concepts into practical systems.
      </p>
    </td>
    <td width="50%" valign="top">
      <h4>Use &amp; Adapt Open-Source Tools</h4>
      <p>
        Browse and fork self-hosted tools like <strong>Zwap</strong> under <a href="https://github.com/iendure">github.com/iendure</a>. Each project ships as small, auditable Bash or PHP you can read end to end, adapt to your environment, and keep independent of third-party SaaS.
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Explore Your Passions &amp; New Skills</h4>
      <p>
        Whether you are tuning Linux systems, writing shell automation, managing domains and digital assets, crafting books in Markdown, or building a personal knowledge garden, keep experimenting and sharpening new skills with <strong>ENDURE</strong>.
      </p>
    </td>
    <td width="50%" valign="top">
      <h4>Connect Across the ENDURE Ecosystem</h4>
      <p>
        Follow ongoing experiments, releases, and video walkthroughs under <strong>@iendure</strong> and <strong>@endure.digital</strong>:
      </p>
      <ul>
        <li><strong>Main Website &amp; Garden:</strong> <a href="https://endure.digital">https://endure.digital</a></li>
        <li><strong>GitHub:</strong> <a href="https://github.com/iendure">https://github.com/iendure</a></li>
        <li><strong>Instagram:</strong> <a href="https://www.instagram.com/endure.digital/">https://www.instagram.com/endure.digital/</a></li>
        <li><strong>Facebook:</strong> <a href="https://www.facebook.com/endure.digital/">https://www.facebook.com/endure.digital/</a></li>
        <li><strong>YouTube:</strong> <a href="https://www.youtube.com/@endure.digital/">https://www.youtube.com/@endure.digital/</a></li>
        <li><strong>YouTube (subscribe):</strong> <a href="https://www.youtube.com/channel/UCQv4j7F_mHMTt1unTHj_t9Q?sub_confirmation=1">direct subscription link</a></li>
        <li><strong>X / Twitter:</strong> <a href="https://x.com/endure_digital">https://x.com/endure_digital</a></li>
      </ul>
    </td>
  </tr>
</table>







## Common Search Terms

<sub>
linux swap · swap partition · activate swap · swapon tool · swap manager ·
bash swap script · interactive swap picker · fzf swap · fzf tool ·
arch linux swap · debian swap · ubuntu swap · fedora swap · vps swap ·
swap partition uuid · lsblk swap · /proc/swaps · swap activation tool ·
dual boot swap · hibernation swap · swap file vs partition ·
self-hosted linux tools · no saas sysadmin · sysadmin bash script ·
linux tui tool · terminal ui bash · open source sysadmin tool ·
shell script linux · bash automation linux · linux utility ·
fzf picker bash · interactive bash script · bash dependency check ·
linux system administration · devops bash tool · linux devops utility ·
swap validation tool · least privilege sudo · swap activation without guesswork ·
fzf interactive cli · bash menu tool
</sub>

## Tags

<sub>
linux · swap · swapon · swapoff · lsblk · fzf · bash · shell-script ·
sysadmin · devops · system-administration · arch-linux · debian · ubuntu · fedora ·
vps · dual-boot · hibernation · uuid · proc-swaps ·
terminal-ui · interactive-cli · linux-utility · automation · self-hosted ·
least-privilege · open-source · mit-license · endure · built-to-last
</sub>

## Part of ENDURE

<p align="center"><a href="https://endure.digital/" title="ENDURE Digital Web Portal"><img src="https://raw.githubusercontent.com/iendure/iendure/refs/heads/main/logo.svg" alt="ENDURE Digital" width="240" /></a></p>

**Zwap is built and maintained by [ENDURE](https://endure.digital/)**,
a house of focused, durable tools. Discover the full catalogue at
[endure.digital/brands](https://endure.digital/brands).

<p align="center">
  <a href="https://endure.digital/">Website</a> ·
  <a href="https://endure.digital/brands">ENDURE brands</a> ·
  <a href="https://github.com/iendure">GitHub</a> ·
  <a href="https://contact.endure.digital/">Contact ENDURE Digital</a> ·
  <a href="https://w.endure.digital/">WhatsApp</a>
</p>

## ENDURE Ecosystem

<p align="center">
  <a href="https://endure.digital/en/lab/">Software Lab (EN)</a> ·
  <a href="https://endure.digital/es/lab/">Software Lab (ES)</a> ·
  <a href="https://www.instagram.com/endure.digital/">Instagram</a> ·
  <a href="https://www.facebook.com/endure.digital/">Facebook</a> ·
  <a href="https://www.youtube.com/@endure.digital/">YouTube</a> ·
  <a href="https://www.youtube.com/channel/UCQv4j7F_mHMTt1unTHj_t9Q?sub_confirmation=1">Subscribe</a> ·
  <a href="https://x.com/endure_digital">X</a>
</p>

<sub>© ENDURE (@iendure) — Fernando José Caicedo Albarello · [endure.digital](https://endure.digital/)</sub>

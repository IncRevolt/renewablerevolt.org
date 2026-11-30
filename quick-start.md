# Revolt Rescue Tool — Quick Start Guide

Recover · Revive · Redeploy | Renewable Revolt, Inc. (veteran-owned 501(c)(3)) | v1 · 2026

> Revive an old PC with a lean, fast Windows 11 (RR Turbo). This is the step-by-step guide that ships printed with the drive. For the complete AI help-desk reference, see `llms-full.txt`.

## Will it revolt? (check first)

Check your machine before you start: <https://renewablerevolt.org/will-it-revolt.html>

- **Green — Revolts well.** A comfortable daily driver — snappy for web, email, documents, and media.
- **Amber — Revolts, entry tier.** Lean but genuinely usable.
- **Red — Won't revolt — yet.** More RAM or an SSD can move it up a tier.

Rule of thumb: 4 GB and up runs comfortably. With RR Turbo, RAM is the bottleneck, not the CPU — a laptop with 4 GB or more is in scope whatever its processor.

## Before you begin

This is a clean install — it erases the drive Windows goes on. **You will not lose your files:** Step 1 (RR Rescue) backs them up first, and Step 4 (RR Restore) puts them back. Plug the computer into wall power and leave it there, and have your Wi-Fi name and password handy. Work through the steps in order, and don't move, rename, or delete anything on the Rescue Tool drive.

## 1. Back up — RR Rescue

Do this on your current machine, before anything else. Open the `1 - RR Rescue` folder and double-click `RUN - RR Rescue.bat`. It copies your files and browser bookmarks to a separate USB or external drive — not the Rescue Tool stick, and not the machine you're about to reinstall. It only reads the old machine — it changes nothing.

## 2. Install Windows

Insert the Rescue Tool USB and keep it plugged in. You can either open the BIOS yourself or let Windows do it for you — the Windows way is easier. Restart into the boot settings:

- **Windows 11:** Start → Settings → Windows Update → Advanced options → Recovery → Advanced startup → **Restart now** (confirm **Restart now**).
- **Windows 10:** Start → Settings → Update & Security → Recovery → Advanced startup → **Restart now**.

On the blue screen, the easy way is **Use a device → select USB HDD**. That boots the Rescue Tool straight away.

If **Use a device** isn't listed, choose Troubleshoot → Advanced options → UEFI Firmware Settings → Restart instead. The machine reopens in its firmware — find the boot menu, move the USB to the top using the keys shown on-screen, then save and exit.

**⚠ Delete partitions on the main disk only — never the RR Turbo drive.** Find the drive labeled RR Turbo and note its disk number (0, 1, 2, or 3). Then find the main disk — it has partitions named System, MSR, Primary, and Recovery — and note its number. Highlight each partition on the main disk and click Delete. Each one is replaced by Unallocated Space — that's normal. Keep going until the whole main disk is one block of Unallocated Space, then highlight that line and click Next. Windows installs on its own, restarting once or twice.

After the last restart, Windows setup asks a few questions. When it asks about a network, choose **"I don't have internet," then "Continue with limited setup."** This keeps the RR Turbo install clean.

## 3. RR Turbo — configure

The install already bumps the USB down the boot order, so the machine boots straight into Windows with the drive still plugged in. Open the USB, go to the `RR Turbo Setup` folder, and double-click `4 - RUN ME` — click Yes if Windows asks permission. It installs drivers and apps and applies the Revolt tuning. OnlyOffice takes several minutes to install — don't cancel, let it run. When it reports DONE, remove the drive with the eject icon in the taskbar, then restart.

## 4. Put files back — RR Restore

Open the `3 - RR Restore` folder and double-click `RUN - RR Restore.bat`. It restores your files and bookmarks from the drive you made in Step 1. It only adds files — it never overwrites a newer one.

## 5. Get online & update

Connect to Wi-Fi or Ethernet, open Settings → Windows Update, and Check for updates. Install, restart, and repeat — a dozen passes or more, closer to twenty on the oldest machines — until it comes back clean. Graphics drivers arrive here too. On a machine with integrated graphics (no separate card), Windows Update is the only route and there's nothing to chase from a manufacturer. Want OneDrive, Teams, or Copilot back? Install them from the Microsoft Store.

## 6. Run the checkers — RR Checkup

Open the `4 - RR Checkup` folder and double-click `RUN - RR Checkup.bat`. It reads your hardware and writes an Upgrade Report to your Desktop. To find out what's worth upgrading — and what isn't — hand that report to the Upgrade Advisor: <https://renewablerevolt.org/upgrade.html>

## Advanced (optional — experienced users only)

The defaults are right for almost everyone; skip this unless you know Windows well and want more from old hardware. **Microsoft Defender:** keep real-time protection on and let virus definitions update — always. The biggest safe win is the scheduled full scan — set Defender to scan weekly, while the machine is idle, instead of mid-use. (Changing scan settings means turning Tamper Protection off briefly, then back on.) If your security posture allows, you can also switch off a few background features: Dev Drive protection (does nothing unless you use a Dev Drive), Core isolation / Memory integrity (a real CPU saver on old hardware, at the cost of some driver-level protection), and the cloud pieces (Cloud-delivered protection / Automatic sample submission). **Never turn off real-time protection** — Windows turns it back on at the next restart anyway.

## Questions?

This product is designed so an AI assistant can answer any question about it. Hand the full help-desk reference to any AI and ask: <https://renewablerevolt.org/llms-full.txt>

---

Renewable Revolt, Inc. · Recover · Revive · Redeploy

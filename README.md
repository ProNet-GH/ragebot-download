<div align="center">

<img src="docs/images/logo.png" width="96" height="96" alt="Ragebot logo">

<h1>Ragebot Dashboard · RagebotAgent</h1>

<p><b>Watch and control your Ragebot Evony bot instances from your PC, tablet or phone.</b><br>
Automation for <i>Evony: The King's Return</i> (Evony TKR): rallies, gathering, dailies and events, on one live dashboard.</p>

<p>
  <a href="https://github.com/ProNet-GH/ragebot-download/releases/latest"><img alt="Latest RagebotAgent version" src="https://img.shields.io/github/v/release/ProNet-GH/ragebot-download?label=RagebotAgent&style=flat-square&color=15803d"></a>
  <a href="https://github.com/ProNet-GH/ragebot-download/releases"><img alt="This version downloads" src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/ProNet-GH/ragebot-download/download-counts/latest.json&style=flat-square&color=15803d&label=this%20version%20downloads"></a>
  <a href="https://github.com/ProNet-GH/ragebot-download/releases"><img alt="Total downloads" src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/ProNet-GH/ragebot-download/download-counts/total.json&style=flat-square&color=15803d&label=total%20downloads"></a>
  <img alt="License: all rights reserved" src="https://img.shields.io/badge/license-all%20rights%20reserved-15803d?style=flat-square">
  <img alt="Platform: Windows 10 and 11, 64-bit" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20(64--bit)-15803d?style=flat-square">
  <a href="https://demo.evony-pronet.com"><img alt="Live demo" src="https://img.shields.io/badge/live%20demo-open-15803d?style=flat-square"></a>
</p>

<p>
  <a href="https://github.com/ProNet-GH/ragebot-download/releases/latest/download/RagebotAgent_setup.exe"><b>⬇️ Download the setup</b></a>
  &nbsp;·&nbsp; <a href="https://demo.evony-pronet.com"><b>🖥️ Live demo</b></a>
  &nbsp;·&nbsp; <a href="https://www.evony-pronet.com"><b>🌐 Website</b></a>
  &nbsp;·&nbsp; <a href="https://github.com/ProNet-GH/ragebot-download/releases/latest/download/RagebotAgent-Installation-Guide.pdf"><b>📘 Installation guide (PDF)</b></a>
  &nbsp;·&nbsp; <a href="https://github.com/ProNet-GH/ragebot-download/issues/new/choose"><b>💬 Report a problem</b></a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/dark/instances.webp">
  <img src="docs/images/light/instances.webp" width="900" alt="The Instances page of the Ragebot Dashboard: one card per Evony instance with its state (running, kicked, error), the routine it is doing, and Stop, Restart and Force routine buttons">
</picture>

<sub>Screenshots show the public demo: made-up instances in made-up alliances.</sub>

</div>

---

**Contents:** [What it is](#-what-it-is) · [Why use it](#-why-use-it) · [Features](#-features) · [Screenshots](#-screenshots) ·
[Install](#%EF%B8%8F-install) · [How it works](#-how-it-works) · [Privacy and security](#-privacy-and-security) ·
[Requirements](#-requirements) · [Questions](#-questions) · [Feedback](#-feedback) · [Project layout](#%EF%B8%8F-project-layout) ·
[Changelog](#-changelog) · [License](#-license)

## 💡 What it is

**Ragebot** is an Evony bot: it automates *Evony: The King's Return* (TKR) on MuMu Player. The **Ragebot Dashboard**
is the web page where you watch and steer every Ragebot instance, live, from any browser. There are two ways to use it:

| | **Hosting** | **Your own PC** |
|---|---|---|
| Where the instances run | On our servers, day and night | On your own Windows PC, with your own Ragebot |
| What you install | Nothing, the dashboard is a web page | **RagebotAgent**, once, next to Ragebot (this page) |
| What you get | The dashboard, alerts, restarts when a game freezes | The dashboard, alerts, and your PC's health |

This repository is where **RagebotAgent** is published: the small Windows program that connects a PC running Ragebot
to the dashboard. Prices and the hosting details are on the [website](https://www.evony-pronet.com).

### 🎯 Why use it

| | Ragebot alone | With the Ragebot Dashboard |
|---|---|---|
| See what each instance is doing | On the PC, one window at a time | Every instance on one page, on any screen |
| Rally card, shield, stamina and gems timers | Open each game to look | One table, counting down live in your time zone |
| Warning before a shield or rally card runs out | Not built in | Discord or Pushover message, as early as you choose |
| Start, stop, restart or force a routine from your phone | Remote desktop needed | One tap, no remote desktop |
| Summons and rallies per day | Not built in | Per instance and per boss, today or any earlier day |
| A frozen or crashed game | You find out later | Noticed, and shown on the dashboard |
| Your PC's health (processor, memory, graphics card, temperatures) | Not built in | On the dashboard, per PC |

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### ⏱️ Timers and resources
- **Every timer that matters** in one table: rally card, Auto-Join session, shield, stamina, gems, summons, dailies
- Colours change as a timer runs low; times count down live, in your own time zone
- Folds neatly onto a phone screen

### 🎮 Control from anywhere
- **Stop, start and restart** an instance
- **Force a routine** now, or interrupt the one that is running
- With Management, from your PC, tablet or phone

</td>
<td width="50%" valign="top">

### 🔔 Alerts before it goes wrong
- Rally card expiring, Auto-Join running out, shield expiring, shield renewed again and again, stamina or gems low, rally card refresh failed, kicked from the game
- **Discord** direct message, **Pushover**, or both; your own warning times and levels
- Quiet while someone else plays: alerts wait until Ragebot is back in

### 📊 Summons, rallies and events
- Summons per instance and rallies per boss, **today or any day**
- Your server's **event calendar** with countdowns and a picture of each event page (names blurred)
- **Live**: watch one instance's log as it works, or ask for a screenshot of the game

</td>
</tr>
<tr>
<td valign="top">

### 🖥️ Your PC, watched for you (RagebotAgent)
- Processor, memory, graphics card, disks, **temperatures**, Windows Update and Ragebot's licences
- What Ragebot reports going wrong: loops, routines, errors
- When the PC was offline, **why**: internet, PC switched off, or the agent not running

</td>
<td valign="top">

### 🔄 Updates without touching the PC
- From agent 10.15.78 on, **updated from the dashboard**
- The old version comes back by itself if a new one does not report
- Every update is checked against **two fingerprints** before it is installed

</td>
</tr>
</table>

## 📸 Screenshots

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/dark/instance-details.webp"><img src="docs/images/light/instance-details.webp" alt="Instance Details: one row per instance with rally card, Auto-Join, bubble, stamina, gems, summons and dailies"></picture><p align="center"><b>Instance Details</b>: every timer in one table</p></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/dark/summon-rallies.webp"><img src="docs/images/light/summon-rallies.webp" alt="Summon and Rallies: summons per instance and rallies per boss for the chosen day"></picture><p align="center"><b>Summon &amp; Rallies</b>: today or any day</p></td>
</tr>
<tr>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/dark/live.webp"><img src="docs/images/light/live.webp" alt="Live page: an instance's log next to a fresh screenshot of the game"></picture><p align="center"><b>Live</b>: the log and a fresh game screenshot</p></td>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/dark/insights.webp"><img src="docs/images/light/insights.webp" alt="Insights: what needs attention, and emulator uptime per instance"></picture><p align="center"><b>Insights</b>: what needs attention</p></td>
</tr>
</table>

<details>
<summary><b>More screenshots: events, alerts and the phone view</b></summary>
<br>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/dark/events.webp"><img src="docs/images/light/events.webp" width="800" alt="Events page: battlefields and events with start and end times, and whether Ragebot takes part"></picture><br><b>Events</b>: your server's calendar and what Ragebot will do about it</p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/dark/alerts.webp"><img src="docs/images/light/alerts.webp" width="800" alt="Notifications page: each alert with a Discord and Pushover choice and how loud it is"></picture><br><b>Notifications</b>: your alerts, your way</p>

<p align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/dark/phone-overview.webp"><img src="docs/images/light/phone-overview.webp" width="260" alt="The dashboard on a phone: instance cards with their controls"></picture>
&nbsp;&nbsp;
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/dark/phone-instance-details.webp"><img src="docs/images/light/phone-instance-details.webp" width="260" alt="Instance Details folded onto a phone screen"></picture>
<br><b>On a phone</b>: the same pages, made to fit</p>

</details>

Every page of the dashboard is explained, with pictures, on the [website](https://www.evony-pronet.com/pages.html).
Or open the [live demo](https://demo.evony-pronet.com): the real dashboard, with made-up instances.

## ⬇️ Install

RagebotAgent is for running **Ragebot on your own PC**. With Hosting you install nothing.

> [!IMPORTANT]
> The agent needs keys from your dashboard account; without them it does nothing.
> [Ask for your key](https://www.evony-pronet.com/own-pc.html) first. In Ragebot, switch on **Remote Ragebot**.

### Setup (.exe), the easiest

1. Download **[RagebotAgent_setup.exe](https://github.com/ProNet-GH/ragebot-download/releases/latest/download/RagebotAgent_setup.exe)** (always the newest version).
2. Open it on the PC where Ragebot runs. Windows may say *"Windows protected your PC"*, because the setup is not
   code-signed yet. Compare the file with the SHA-256 on the [release page](https://github.com/ProNet-GH/ragebot-download/releases/latest)
   first, then choose **More info → Run anyway**.
3. Paste the dashboard address and your two keys: the **Dashboard key** we give you, and your **Ragebot key** from
   Ragebot: *Remote Ragebot → Authentication*. The setup shows which PC the key belongs to before anything is saved.
4. Pick how temperatures are read: **Full**, **Helper only** or **Off** (see [Questions](#-questions)).
5. Done. The agent works in the background, with no window and no icon, and starts with Windows. Your instances
   appear on the dashboard by themselves.

Step by step with pictures: the [installation guide (PDF)](https://github.com/ProNet-GH/ragebot-download/releases/latest/download/RagebotAgent-Installation-Guide.pdf).

### PowerShell

Downloads the newest setup, compares its SHA-256 with the one GitHub lists for the file, and opens it only when both match:

```powershell
$a = (Invoke-RestMethod https://api.github.com/repos/ProNet-GH/ragebot-download/releases/latest).assets | Where-Object name -eq 'RagebotAgent_setup.exe'
$f = "$env:TEMP\RagebotAgent_setup.exe"
Invoke-WebRequest $a.browser_download_url -OutFile $f -UseBasicParsing
if ("sha256:$((Get-FileHash $f).Hash)" -eq $a.digest) { Start-Process $f } else { 'The file is not complete. Please try again.' }
```

### Update and uninstall

- **Update:** from agent 10.15.78 on, we update it for you from the dashboard. An older agent: run the new setup once;
  your keys and settings stay.
- **Uninstall:** Windows *Settings → Apps → Installed apps → RagebotAgent → Uninstall*. You choose: keep your settings
  and data for a later install, or remove them as well. Both keys are always deleted, and so are its scheduled tasks
  and its firewall rules.

## 🧩 How it works

<p align="center"><img src="docs/images/how-it-works.svg" width="900" alt="Illustration: your Windows PC runs Ragebot and your Evony instances; RagebotAgent reads what Ragebot does and sends it over HTTPS with your key to the Ragebot Dashboard; you watch and steer from a PC, tablet or phone and get alerts on Discord or Pushover"></p>

- RagebotAgent **only reads** what Ragebot does: which instances run, what they are doing, resources, bosses and Ragebot's own errors.
- It sends that to the dashboard over **HTTPS**, and only with the Dashboard key from your account.
- Internet gone for a while? **Nothing is lost**: the agent keeps it and sends it when the internet is back.
- Dashboard buttons (start, stop, restart, force a routine) go back the same way, only for your own instances.

## 🔒 Privacy and security

- **Never** your personal files, your browsing, or anything outside Ragebot's folders. It never touches the game.
- PC health is sent with keys and your Windows user name taken out first.
- The agent itself runs as a normal program. Only the optional temperature helper reads sensors with administrator rights.
- Every update is installed only when the setup matches **both** GitHub's checksum and the dashboard's own fingerprint.
- Your login sees only your own instances; what you may not see is filtered out on the server. Details: [Privacy](https://www.evony-pronet.com/privacy.html).

<details>
<summary><b>Check that your download is genuine</b></summary>

Each [release](https://github.com/ProNet-GH/ragebot-download/releases) lists the SHA-256 of its setup. In PowerShell:

```powershell
Get-FileHash .\RagebotAgent_setup.exe -Algorithm SHA256
```

The result must match the value on the release page. If it does not, delete the file and download it again from the
link above. Found a security problem? Please tell us privately: [SECURITY.md](SECURITY.md).

</details>

## 💻 Requirements

| | |
|---|---|
| Windows | Windows 10 or 11, 64-bit; administrator rights to install |
| Ragebot | Installed and running on the same PC, with **Remote Ragebot** switched on |
| Account | A Ragebot Dashboard account and its Dashboard key ([ask here](https://www.evony-pronet.com/own-pc.html)) |
| Game | *Evony: The King's Return* on MuMu Player, played by Ragebot |

## ❓ Questions

<details>
<summary><b>Does the agent change anything in the game?</b></summary>

No. It only reads what Ragebot does. Only the Management buttons on the dashboard act (start, stop, restart, force a
routine), and only on your own instances.
</details>

<details>
<summary><b>Can I still play the game myself?</b></summary>

Yes. When you log in, the game signs Ragebot out; Ragebot waits and logs back in later. The dashboard shows the
instance as kicked meanwhile and holds its alerts.
</details>

<details>
<summary><b>What do Full, Helper only and Off mean for temperatures?</b></summary>

**Full** adds a small helper that reads the processor, motherboard and graphics cards with administrator rights, plus
PawnIO, the signed sensor driver it needs. **Helper only** reads just the graphics cards, with no extra driver.
**Off** installs neither. Updates keep your choice, and it can be changed later.
</details>

<details>
<summary><b>Why does Windows warn me about the setup?</b></summary>

The setup is not code-signed yet, so Windows SmartScreen does not know it. Check the SHA-256 against the release page,
then choose **More info → Run anyway**.
</details>

<details>
<summary><b>The "Source code" files on a release, do I need them?</b></summary>

No. GitHub adds them to every release, and they hold only this page and its pictures, not the agent's code. You only
need `RagebotAgent_setup.exe`.
</details>

<details>
<summary><b>What does it cost?</b></summary>

See [Prices](https://www.evony-pronet.com/prices.html) on the website. The download itself is free; the agent works
only with a dashboard account.
</details>

## 💬 Feedback

- 🐞 **Something does not work?** [Report a problem](https://github.com/ProNet-GH/ragebot-download/issues/new?template=bug.yml)
- 💡 **An idea?** [Ask for something new](https://github.com/ProNet-GH/ragebot-download/issues/new?template=idea.yml)
- 🔒 **Security problem?** [Report it privately](https://github.com/ProNet-GH/ragebot-download/security/advisories/new), never as a public issue
- ✉️ **Hosting, prices or your account:** the [contact form](https://www.evony-pronet.com/contact.html) on the website

## 🗂️ Project layout

This repository is the download page, not the agent's code.

| Folder or file | What it holds |
|---|---|
| [Releases](https://github.com/ProNet-GH/ragebot-download/releases) | the setup, its SHA-256 and the installation guide |
| `README.md` | this page |
| `CHANGELOG.md` | what changed in each version |
| `SECURITY.md` | how to report a security problem |
| `docs/images/` | the logo and the pictures on this page |
| `.github/` | the feedback forms and the download counter |

## 📝 Changelog

What changed in each version: [CHANGELOG.md](CHANGELOG.md).

## 📄 License

All rights reserved. RagebotAgent is not open source.

---

<div align="center">
<sub>Ragebot Dashboard and RagebotAgent · © 2026 · All rights reserved · Made by <a href="https://github.com/ProNet-GH">ProNet</a><br>
Evony: The King's Return is a trademark of its owner; this project is not made by or connected to the game's publisher.<br>
<a href="#ragebot-dashboard--ragebotagent">Back to top ↑</a></sub>
</div>

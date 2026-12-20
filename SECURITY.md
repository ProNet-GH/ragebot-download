# Security

## Report a problem privately

Found a security problem in RagebotAgent, its setup or the Ragebot Dashboard? Please **do not** open a public issue.
Use GitHub's private form instead: [Report a vulnerability](https://github.com/ProNet-GH/ragebot-download/security/advisories/new).
Only the maintainer sees it. You get an answer there, and a fix is released as a new version.

## Supported versions

Only the newest release gets fixes. The dashboard can update RagebotAgent 10.15.78 and newer for you;
older versions: run the newest setup once.

## What the agent does on your PC

- Installs to `C:\Program Files\Ragebot Automation\RagebotAgent` and runs as a normal program, started with Windows.
- **Reads** Ragebot's own folders and API, plus the PC's health (processor, memory, graphics card, disks,
  temperatures, Windows Update); never your personal files, your browsing or the game itself.
- Sends to the dashboard over HTTPS, and only with the Dashboard key from your account.
- PC health reports have keys and your Windows user name taken out before they are sent.
- Optional temperature helper (**Full** or **Helper only** in the setup) reads sensors with administrator rights;
  **Off** installs none of it.
- Adds a Windows Firewall rule for itself, and allows new versions of Ragebot only when Ragebot.exe is signed by its
  publisher or its folders are protected like Program Files. It never changes a firewall rule you made.
- Updates are installed only when the setup matches **both** GitHub's SHA-256 and the dashboard's own fingerprint;
  if a new version does not report, the previous one comes back by itself.

## Check a download

Every release lists the SHA-256 of its setup. Compare it with:

```powershell
Get-FileHash .\RagebotAgent_setup.exe -Algorithm SHA256
```

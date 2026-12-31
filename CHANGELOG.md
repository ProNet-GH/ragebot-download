# Changelog

Every public version of **RagebotAgent**, newest first. Only the newest version can be downloaded: [download the newest version](https://github.com/ProNet-GH/ragebot-download/releases/latest). Older versions are listed on [Releases](https://github.com/ProNet-GH/ragebot-download/releases) for information only.

## 10.22.0 - 2026-12-31

**Added**
- Records why Ragebot stopped: closed, crashed, not responding, ended from outside, or out of memory
- Uninstalling asks whether to keep the settings and data or remove them too; both keys are always deleted

## 10.21.0 - 2026-12-24

**Added**
- The agent has its own logo: on the setup file and in the setup window, in Windows' list of installed apps and in the Start menu. Nothing else changed

## 10.20.4 - 2026-11-25

**Changed**
- On a workstation whose network is set to Public, new Ragebot versions are allowed on that network too (as Allow in Windows' question does), so it no longer asks there

## 10.20.3 - 2026-11-25

**Security**
- Ragebot.exe's signature is checked against Ragebot's own publisher, so new Ragebot versions are allowed through Windows Firewall on every workstation - a changed or differently signed file never is, and a file swapped in later loses the rule at once (10.20.2 was not released)

## 10.20.1 - 2026-11-25

**Added**
- Each new Ragebot version is allowed through Windows Firewall before it first starts, so Ragebot updates no longer ask - only where Ragebot's files are signed by its publisher or protected like Program Files (else Windows asks as before); a PC's own firewall choices are never changed
- Reports when a Windows Firewall question waits on the screen (any program, never which one) and whether the running Ragebot is allowed

## 10.19.0 - 2026-11-22

**Security**
- An update, the version kept to go back to and a temperature-helper change are installed only when the setup matches GitHub's checksum AND the dashboard's own fingerprint

## 10.18.0 - 2026-11-21

**Changed**
- The Windows Update list is sent when it changes or every 30 minutes instead of with every one-minute sample (much less stored on the server)
- Boss cache: fewer log lines and less work per poll; the agent also builds and tests on other systems again

**Fixed**
- Boss cache: a slow reply no longer switches off castles, cities, pyramids and tiles until the agent restarts; a change of a tile's quantity or a castle's data is sent at once; a change that could not be queued is sent again

## 10.17.6 - 2026-11-20

**Security**
- The folder-rights step of every install and dashboard update locks the data folders while it checks them and never follows or changes a linked file elsewhere on the PC

## 10.17.5 - 2026-11-19

**Security**
- Every install and every update from the dashboard takes away the write rights older installers gave every Windows account on the agent's folder - only the agent's own account keeps writing its queue, logs and backups

## 10.17.2 - 2026-11-18

**Fixed**
- A damaged progress file no longer makes the agent send old history again; a failed download can be retried; switching Ragebot's database mode checks again that Ragebot is closed

**Security**
- Database readers can only read, program and scan paths held to the allowed folders, the folder rights stay narrow after an update from the dashboard
- The off-server backup copy keeps at least a week of copies whatever the server asks, takes at most one a day and refuses odd or oversized files

## 10.17.0 - 2026-11-09

**Added**
- Answers Check agent with its version and the data still waiting to be sent, and Check Ragebot with how fast Ragebot's own API answered and its instances, or why it did not

## 10.16.1 - 2026-11-07

**Fixed**
- Graphics memory without nvidia-smi is read from Windows' own adapter list: built-in graphics send the PC's RAM they use and may use, each card its own memory

## 10.16.0 - 2026-11-07

**Added**
- Reads the processor's temperature from Core Temp when it runs - old and new CPUs, without the PawnIO driver
- Windows starts the agent again within 5 minutes if it ever stops, instead of waiting for the next sign-in

## 10.15.84 - 2026-11-06

**Added**
- A failed boss summon is sent whole, from the routine's start to its end, for Routines Errors; very long log lines are shortened on the PC

**Changed**
- A new log reading starts at the end of the log files instead of reading their whole history

## 10.15.83 - 2026-11-06

**Fixed**
- The agent sends which temperature helper the PC has (10.15.82 worked it out but never sent it)

## 10.15.82 - 2026-11-05

**Added**
- The setup asks how to read temperatures: Full (helper and sensor driver), Helper only (graphics cards, no driver) or Off; updates keep the choice, and the dashboard can change it

**Changed**
- Temperatures: the processor's package and the graphics card's core are reported, not the hottest sensor; with Helper only, OpenHardwareMonitor's processor readings still count

**Fixed**
- A graphics card named only by its brand gets its own temperature

## 10.15.81 - 2026-11-05

**Added**
- Real processor, graphics card and motherboard temperatures without any extra program: a small helper installed with the agent reads them with administrator rights, the agent itself stays a normal program

## 10.15.80 - 2026-11-05

**Added**
- Keeps a record when the dashboard cannot be reached - no network, internet down, DNS, or only the dashboard - and sends it once it can
- Records each start: when Windows started and whether its previous run stopped the normal way

**Security**
- The updater checks its folders before it reads a request

## 10.15.79 - 2026-11-02

**Security**
- The updater writes only in its own protected folder and refuses folders replaced by links

## 10.15.78 - 2026-11-02

**Added**
- Update from the dashboard: a separate updater installs only our own checked release and goes back when the new agent does not answer
- Every hardware-monitor temperature is sent with its CPU, GPU or board

**Fixed**
- Windows Update's last check is the one Settings shows

## 10.15.76 - 2026-11-02

**Added**
- CPU temperature from the motherboard sensor when the hardware monitor does not know the CPU

**Changed**
- The reason for a missing temperature also names the sensors

**Removed**
- An unused collector kind

## 10.15.74 - 2026-11-01

**Added**
- AMD and Intel graphics card temperature, from LibreHardwareMonitor or OpenHardwareMonitor
- When a CPU or GPU temperature is missing, the agent says why (which monitor runs and what it shows)

**Changed**
- The UI failure and screen-reading collectors also list log files in one read per folder

## 10.15.73 - 2026-11-01

**Changed**
- PCs with a long Ragebot log history: log files are listed in one read per folder instead of opening each one, so a round takes seconds instead of minutes
- Read positions are saved once per round instead of after every collector, and the queue's size counts only events

## 10.15.72 - 2026-11-01

**Fixed**
- Infrastructure GPU: a remote-desktop or emulator display adapter is no longer named as the graphics card; the card itself is

## 10.15.71 - 2026-11-01

**Fixed**
- Marking the logs as read by hand right after stopping the agent was refused for two minutes and marked only one log; it now works at once

## 10.15.70 - 2026-11-01

**Fixed**
- First install on a PC with a long Ragebot history: the setup marked only one log as already read, so the agent replayed all past logs, stalled and crashed; it now writes the keys first and marks every log

## 10.15.69 - 2026-11-01

**Added**
- Sends the reason when a part fails (keys and Windows user names removed first), parts that could not start, and failed uploads - shown on Infrastructure

**Changed**
- No Ragebot API key in the agent's settings is now said plainly instead of calling Ragebot without one

## 10.15.68 - 2026-10-31

**Changed**
- Windows Update: read again within a minute or two after Windows checks, downloads or installs, instead of only once an hour

**Fixed**
- Windows Update on Windows 10: driver offers Windows never shows in Settings nor installs are no longer listed

## 10.15.67 - 2026-10-30

**Changed**
- Windows Update: reads the list Windows Settings itself shows (Windows 11 24H2 or newer) instead of the whole update catalogue, with Windows' reason per update; Windows 10 keeps the catalogue


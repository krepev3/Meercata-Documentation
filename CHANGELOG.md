# Meercata changelog

[Project overview](README.md) · [v2.00 on Debian Linux](#meercata-v200) · [v1.00 on Windows](#meercata-v100)

This is the shared history of the two Meercata editions. Dates refer to development, testing or publication as indicated. A **dev** number identifies a development build within v2.00.

## Meercata v2.00

**Debian Linux · Latest public build on 30 December 2026 · `2.0.0.dev37`**

### December 2026

| Date | Milestone | What changed for operators |
| --- | --- | --- |
| 30 Dec | Dev37 published | Published the [Debian installer and verification file](https://github.com/krepev3/Meercata/tree/57052f84923effa75d3475daa77e8243d9046b67/Meercata-v2.00-DebianLinux/dist) as `2.0.0~dev37-2`. Rebuilding the package produced an identical installer. |
| 28–29 Dec | Dev35–37 · Capture health | The sensor can allow more time for a temporary warning to clear after a restart. Operators can receive capture reports every ten seconds and choose whether to include network details. |
| 28 Dec | Dev33–34 · Guided updates | Added updates to the main menu. Meercata finishes work in progress, briefly stops active capture, installs the update and checks the services before reopening the menu. Traffic during the pause is missed. |
| 26–27 Dec | Dev31–32 · Sensor pairing | Operators can generate a key on the sensor and verify its identity and connection before activating forwarding. They can pause and resume delivery while detection continues. |
| 24 Dec | Dev30 · Connection checks and updates | Added a warning when the computer starts using a different connection. Added a way to verify and install signed updates from a configured source. |
| 14–23 Dec | Dev29 · Recovery after disconnection | Added optional recovery when capture keeps losing traffic after reconnection. Corrected the loss calculation and recorded why a recovery check failed. |
| 10–12 Dec | Field checks | Checked monitoring during downloads, log changes and an extended run. [See the measured results below](#field-checks). |
| 8–9 Dec | Dev25–28 · Daily IDS operation | Added recent alert history, controlled start and stop, scheduled delivery with retries and a choice of network connection. Operators confirm which connection to monitor. |

### August to November 2026

| Date | Milestone | What changed |
| --- | --- | --- |
| 8–29 Nov | Operator menu and dev25 | Restored numbered navigation, checked that monitoring resumed after a reboot and added live alerts grouped by priority. |
| 26 Aug–9 Oct | Dev22–24 | Recorded changes in sensor health and saved notifications for delivery when the receiving system became available again. |
| 22–25 Aug | Dev17–21 | In isolated labs, verified that selected traffic could be blocked while other traffic passed. Tested what happened when inspection stopped, the system became overloaded or the machine restarted. Public IPS activation remains disabled. |
| 12–15 Aug | Packaging, rule checks and recovery | Added repeatable installation packages, checks for changes to detection rules and recovery tests after crashes and restarts. |
| 10 Aug | Start of v2.00 | Used the earlier Linux prototype as a reference. Began recording changes, checking health and restoring the last working state when a change failed. |

### Field checks

These results describe individual tests on one laptop. They do not establish maximum capacity or continuous availability.

| Question | Observation |
| --- | --- |
| Did capture keep up during downloads? | Across three limited downloads, all 77 health checks passed and the sensor reported no new capture drops. |
| Did alerts arrive when Suricata started a new log file? | The receiver accepted 107 events across six scheduled runs. All eight test alerts arrived, with no duplicate requests or gaps reported. |
| How long did the stability run last? | The run ended after **14 hours 13 minutes** when the network connection was interrupted. All 853 samples were healthy, with no new capture drops. The planned 24-hour test remained incomplete. |

[Detailed v2.00 change record](https://github.com/krepev3/Meercata/blob/57052f84923effa75d3475daa77e8243d9046b67/Meercata-v2.00-DebianLinux/CHANGELOG.md) · [Testing record and remaining work](https://github.com/krepev3/Meercata/blob/57052f84923effa75d3475daa77e8243d9046b67/Meercata-v2.00-DebianLinux/PRODUCTION-ROADMAP.md)

## Meercata v1.00

**Windows · Released 22 August 2026**

The Windows release gave operators one place to check Suricata, follow new detections and collect evidence for review.

| Date | Milestone | What changed |
| --- | --- | --- |
| 22 Aug 2026 | Operations manual | Published the [English handbook](manuals/windows/Meercata_Windows_Operations_Manual_v1.00.pdf) with setup instructions, daily checks, troubleshooting and a quick reference. |
| 22 Aug 2026 | Windows release | Added Windows launchers, administrator access checks and automatic discovery of Suricata and its logs. The monitor distinguishes an alert from a confirmed block. Configuration changes use a backup and validation so a failed change can be reversed. |
| 21–22 Aug 2026 | Deployment checks | Verified passive detection with Suricata and Npcap. The service started automatically and loaded 41,147 rules from 45 files. Operators could follow new evidence in a second window while the monitor kept collecting events. |

The [Windows validation record](https://github.com/krepev3/Meercata/blob/954955f74141fb501625b07e587cff66725c5af1/Meercata-v1.00-Windows/README.md) reports 50 tests passed and two platform-specific tests skipped. The validated installation used passive detection.

[How changes are developed and tested](SDLC.md) · [How operators use each version](WORKFLOWS.md)

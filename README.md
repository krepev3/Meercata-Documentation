# Meercata Documentation

**[Read the main changelog](CHANGELOG.md)** · [Development lifecycle](SDLC.md) · [Infrastructure](INFRASTRUCTURE.md) · [Operator workflows](WORKFLOWS.md)

Suricata inspects network traffic and raises alerts when it finds a match. Meercata helps operators run Suricata, check that monitoring is working and review those alerts.

## Two versions, two platforms

| Version | Platform | What operators can do |
| --- | --- | --- |
| [Meercata v1.00](CHANGELOG.md#meercata-v100) | Windows | Check the service, watch live events and keep a readable record for investigation. |
| [Meercata v2.00](CHANGELOG.md#meercata-v200) | Debian Linux | Manage capture, check sensor health, forward selected alerts and verify recovery after an interruption. |

**Latest milestone · 30 December 2026.** The [dev37 development build](CHANGELOG.md#meercata-v200) lets operators check for missed traffic and optionally share details about the network being monitored. Windows v1.00 remains a separate release.

Both versions support intrusion detection (IDS), which observes traffic and raises alerts. Intrusion prevention (IPS) can also block traffic. The [infrastructure overview](INFRASTRUCTURE.md) explains which capabilities have been tested on each platform.

## Find your starting point

| If you want to know… | Start here |
| --- | --- |
| What changed, when, and why did it matter? | [Milestones for both versions](CHANGELOG.md) |
| How does a field observation become a tested release? | [Software development lifecycle](SDLC.md) |
| Which information stays on the sensor and what can it share? | [Infrastructure and information flow](INFRASTRUCTURE.md) |
| How do I review an alert, connect a sensor or handle an interruption? | [Day-to-day workflows](WORKFLOWS.md) |

## Operator references

- [Windows v1.00 Operations Manual (PDF)](manuals/windows/Meercata_Windows_Operations_Manual_v1.00.pdf) covers setup, daily operation, troubleshooting and maintenance.
- The [Meercata project](https://github.com/krepev3/Meercata) includes the Windows and Debian Linux editions. The earlier Bash project has a separate history.

<details>
<summary>Windows v1.00 installation order</summary>

1. Install Python 3.10 or newer and make it available on the system path.
2. Install Npcap and confirm its driver is running.
3. Install Suricata for Windows with a readable configuration, valid rules and event logging enabled.
4. Launch Meercata v1.00 as administrator and select **Check requirements**.

Install these dependencies separately. The manual uses example network addresses reserved for documentation.

</details>

## License

This documentation repository has no license file. Public visibility alone does not grant permission to reuse, modify or redistribute its contents.

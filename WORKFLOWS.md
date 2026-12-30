# Operator workflows

[Project overview](README.md) · [Changelog](CHANGELOG.md) · [Development workflow](SDLC.md#development-workflow) · [Infrastructure](INFRASTRUCTURE.md)

## From traffic to review

```mermaid
flowchart TD
    A["Check the monitored connection"] --> C["Suricata records a rule match"]
    C --> D["View the alert locally"]
    C -->|Optional in v2.00| E["Queue and send selected alerts"]
    E --> F{"Delivery confirmed?"}
    F -->|Yes| G["Save the receipt"]
    F -->|No| H["Retry or flag for review"]
    D --> I["Decide whether to investigate"]
    G --> I
```

An alert means a rule matched. A normal connection can also trigger a rule. Check the event time, priority, affected devices and recorded action before deciding whether to investigate further. A delivery receipt confirms that the receiver accepted the event. If delivery fails temporarily, Meercata retries. It sets persistent failures aside for review.

## v1.00 · Review alerts on Windows

1. **Check readiness.** Confirm that Suricata is running and the selected network connection is in use.
2. **Collect new evidence.** Open **Suricata control → Monitor** and leave it running. It begins with new events.
3. **Review the record.** In a second window, open **Threat Monitoring** to read recent evidence and follow new entries.
4. **Finish the review.** Closing the viewer leaves collection running. Stopping the monitor ends collection of new evidence while the existing Suricata service continues.

[Windows Operations Manual, chapters 3–7 (PDF)](manuals/windows/Meercata_Windows_Operations_Manual_v1.00.pdf)

## v2.00 · Connect a sensor and verify delivery

1. **Choose the connection.** Confirm that the sensor sees traffic and that new events are appearing locally.
2. **Pair the sensor.** Generate a pending key in Meercata. Enter it in the trusted receiver's sensor registration form.
3. **Test the connection.** Check that the sensor name and monitored connection match the intended registration. The connection test sends no alert.
4. **Activate and confirm.** Complete activation, select the alert priorities and enable or resume forwarding. Verify that a new test alert appears at the receiver and has a delivery receipt.

## v2.00 · When an alert is missing

| What you see | What to check next |
| --- | --- |
| No new local events | Confirm the computer still uses the monitored connection. Check that the traffic count increases and look for new capture losses. |
| The alert is visible locally only | Check the priority selection, forwarding schedule, receiver connection and waiting alerts. |
| The connection test passes but older alerts are missing | Review delivery receipts and alerts set aside after failed attempts. Check which events already arrived before retrying any missing ones. |
| Reports stop arriving | Check the time of the last report. Verify the sensor locally before assuming it is healthy or offline. |

## v2.00 · Planned maintenance

**For a registration change**, pause forwarding, confirm the delivery worker has finished, pair the sensor and verify the destination before resuming. Check that waiting alerts are being delivered. A long pause can outlast the locally retained logs.

**For a software update**, allow for a brief gap in capture. On a configured signed update channel, Meercata verifies the download, finishes active work and pauses capture for installation. Afterward, confirm the expected version, restored schedules, fresh traffic and delivery of a new test alert.

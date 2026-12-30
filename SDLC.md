# How a Meercata change reaches operators

[Project overview](README.md) · [Changelog](CHANGELOG.md) · [Infrastructure](INFRASTRUCTURE.md) · [Operator workflows](WORKFLOWS.md)

The software development lifecycle (SDLC) starts with a problem an operator can describe. Each change needs a clear goal, a test and a record of what happened after installation.

## Development workflow

```mermaid
flowchart TD
    A["Observe a problem"] --> B["Define the expected result"]
    B --> C["Build the change"]
    C --> D{"Did the checks pass?"}
    D -->|No| E["Review the failure"]
    E --> C
    D -->|Yes| F["Publish the build and describe its limits"]
    F --> G["Check the installed sensor"]
    G -->|New issue| A
```

## What each stage produces

| Stage | Question | Record |
| --- | --- | --- |
| Understand | What did the operator see? | A short description of the problem and its effect on monitoring. |
| Plan | What should change, and what must keep working? | A success condition, known risks and a recovery plan. |
| Build | Which version and platform need the change? | A versioned change that can be tested separately. |
| Test | What happens during normal use and when something fails? | Results from automated checks, an isolated lab or a field trial, with the environment identified. |
| Publish | What can operators use and what remains experimental? | A dated changelog entry, supporting guidance and the applicable release files. |
| Follow up | Did monitoring resume and did alerts arrive? | Checks after installation and any remaining issue for the next cycle. |

## Example · A running sensor that missed traffic

**Observation.** During a December 2026 field trial, a network interruption ended an extended monitoring run. After connectivity returned, the service was running, but capture losses grew and a test alert failed to appear.

**Decision.** A running service alone could not establish that monitoring had recovered. Meercata now requires two consecutive healthy readings that show the sensor is capturing and processing traffic without new losses.

**Change and test.** Dev29 added optional recovery after a connection returned. A controlled interruption confirmed that the sensor could recover and detect a test event again. A later case showed that a temporary warning could outlast the initial check. Dev35 gave the sensor extra time when traffic was flowing without loss and only that warning remained. The same checks still had to pass.

**Follow-up.** Dev36 and dev37 made it easier to see capture loss and identify the monitored connection remotely. The [original field result](CHANGELOG.md#field-checks) remains recorded as an interrupted run.

[Read the recovery test record](https://github.com/krepev3/Meercata/blob/57052f84923effa75d3475daa77e8243d9046b67/Meercata-v2.00-DebianLinux/IDS-NETWORK-RECOVERY.md)

# Where Meercata runs

[Project overview](README.md) · [Changelog](CHANGELOG.md) · [Development lifecycle](SDLC.md) · [Operator workflows](WORKFLOWS.md)

A **sensor** is the computer running Suricata and Meercata. Its view depends on the network connection selected for monitoring. For example, a laptop that switches from Wi-Fi to a cable can leave the sensor watching a quiet connection.

## What runs where

```mermaid
flowchart TD
    subgraph Host["Sensor computer"]
        A["Selected network connection"] --> B["Suricata inspects traffic"]
        B --> C["Local event log"]
        C --> D["Meercata reads alerts and checks health"]
        B -->|Sensor status| D
    end
    D --> E["Operator reviews the sensor locally"]
    D -->|Optional in v2.00| F["Trusted receiver"]
```

Suricata applies detection rules and records what it sees. Meercata reads those records, checks the sensor and gives the operator a way to review activity. Local detection can continue while forwarding is paused.

## How the editions differ

| Responsibility | v1.00 · Windows | v2.00 · Debian Linux |
| --- | --- | --- |
| Observe traffic | Suricata uses the Windows capture driver, Npcap. | Suricata monitors the connection confirmed by the operator. |
| Review events | A running monitor saves new alerts in a readable evidence file. | Operators can review recent alerts or watch new ones by priority. |
| Check health | The operator checks the Windows service, capture settings and new events. | Meercata also checks traffic progress, missed packets and the freshness of the event log. |
| Share information | The documented workflow keeps evidence on the computer. | The operator can pair a sensor with a receiver and choose what to send. |

## What can leave a v2.00 sensor

The sensor initiates an encrypted connection to the configured receiver. Each type of report serves a different purpose.

| Information | When it is shared |
| --- | --- |
| Selected alerts, including time, priority and network endpoints | When forwarding is enabled. High and medium priorities are selected by default. The operator can include low-priority alerts. |
| Capture counts and losses | When capture reporting is enabled, approximately every ten seconds. |
| Link state, network addresses, gateway and DNS servers | Only when the operator separately enables network sharing for the selected receiver. |

Forwarded alerts exclude packet contents. A missing health report means the current condition is unknown. A reading of zero means the sensor reported no capture drops during that interval.

## Detection and prevention

**Detection (IDS)** observes and reports activity. **Prevention (IPS)** can block traffic. A capture drop means the sensor missed traffic during inspection. It does not establish that a connection was blocked.

Windows v1.00 was validated for detection. Blocking requires a compatible Suricata build with WinDivert support. In isolated Linux labs, v2.00 passed tests for blocking and recovery. The public dev37 build keeps IPS activation disabled.

[Follow an alert through the system](WORKFLOWS.md) · [Review the milestones](CHANGELOG.md)

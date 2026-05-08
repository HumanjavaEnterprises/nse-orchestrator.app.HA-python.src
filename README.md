# NSE Orchestrator for Hermes Agent

**The nervous system for sovereign Hermes Agents.**

Four tools to wire the five pillars (identity, wallet, calendar,
social, alignment) into a coherent whole — health monitoring,
cross-pillar coherence checks, and status reflection. Mirrors the
OpenClaw [`pip install nse-orchestrator`](https://pypi.org/project/nse-orchestrator/) SDK.

## Install

```bash
hermes plugins install HumanjavaEnterprises/nse-orchestrator.app.HA-python.src
```

## Tools

| Tool | Purpose |
|---|---|
| `nse_init` | Create the entity, auto-detect available pillars |
| `nse_check` | Cross-pillar coherence check on a proposed action — returns verdicts + escalate decision |
| `nse_health` | Per-pillar health (active / available / missing) |
| `nse_status` | Full entity status |

## Pillars

The orchestrator detects pillars by importing the underlying Python
packages (`nostrkey`, `nostrwalletconnect`, `nostrcalendar`,
`nostrsocial`, `social_alignment`). Install the corresponding HA
plugins to make pillars available to the orchestrator at runtime.

## Sibling

OpenClaw build: [`nse-orchestrator.app.OC-python.src`](https://github.com/HumanjavaEnterprises/nse-orchestrator.app.OC-python.src).

MIT License.

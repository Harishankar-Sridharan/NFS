---
description: "Triggers and switches of Circulation."
---

# Triggers and switches

## Triggers (triggers)

* `directory-trigger` and `url-trigger` scan, every `scan-time-interval` milliseconds, the directories (or URLs) of the mediums that reference them. A single trigger can drive several mediums.
* `instant-trigger` generates events at scheduled times, either with a cron expression (`cron-periodicity` attribute, see [Cron expressions](cron-expressions.md)), or with an initial delay (`startMinute`) and a period (`period`: 0 minute, 1 day, 2 week; `periodLength`).
* With `synchronized` set to `true` (default), a trigger firing is canceled if the previous one has not finished. Recommended for frequent imports.

## Switches (interruptors)

A `business-lock-interruptor` stops a listener (and its medium) while the appointments of a region are locked, then restarts it when they are unlocked.

| Tag | Value |
| --- | --- |
| `resource-type` | `LOCK_APPOINTMENTS_ON_REGION` (the only accepted value). |
| `selector` | External reference of the region. |
| `listener-to-interrupt` | ID of the listener to interrupt. |

```
<interruptors>
  <business-lock-interruptor>
    <id>verrou-region-sud</id>
    <resource-type>LOCK_APPOINTMENTS_ON_REGION</resource-type>
    <selector>REG-SUD</selector>
    <listener-to-interrupt>import-csv-ecouteur</listener-to-interrupt>
  </business-lock-interruptor>
</interruptors>
```

While the listener is interrupted, an HTTP call to it receives a failure response with the error code `LOCK`.

Previous: [Transformers and connections](transformers-and-connections.md)
Next: [Circulation result format](circulation-result-format.md)

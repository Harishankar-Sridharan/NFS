---
description: "Circulation filtering routers, forward-router and routers-distributor."
---

# Filtering routers

A filtering router filters, directs, or completes the message, then passes it to another router. Declare filtering routers in the `routers` / `filter-routers` section of a block.

## List of filtering routers (filter-routers)

| Tag | Role | Main parameters |
| --- | --- | --- |
| `forward-router` | Passes the message to a router, then, depending on the result, to a success router or an error router; then passes the outcome to a result router (see below). | `router`, `success-router`, `error-router`, `result-router` |
| `routers-distributor` | Distributes the message to several routers (see below). | `method`, list of `router` |
| `check-status-appointment-router` | Passes on only the appointments whose status is in the list; the others are ignored without error. | `router`, `include-status`/`status-id` |
| `check-progression-step-appointment-router` ◆ | Filters appointments by progression step. | `include-progression-step`/`progression-step-id` |
| `check-task-type-appointment-router` ◆ | Filters appointments by task type. | `include-entities` (`entity-id` or `entity-extref`) |
| `check-task-type-group-appointment-router` ◆ | Filters by task type group. | `task-type-group-id`, `task-type-group-extref` |
| `by-region-appointment-router` | Directs by the region of the appointment. | `region-router` (`region-id`, `router`), `default-router` |
| `by-extapp-appointment-router` | Directs by the external application that issued the appointment. | `extapp-router` (`extapp-name`, `router`), `default-router` |
| `by-extref-appointment-router` | Separates appointments with and without an external reference. | `router-if-extref`, `router-if-no-extref` |
| `by-entity-kind-router` | Directs by the entity type of the exchange model. | `entity-kind-router` (`entity-name`, `router`), `default-router` |
| `by-entity-change-context-router` | Directs by the context of the change (import, web service, batch, and so on). | `entity-change-context-code`, `default-router` |
| `by-entity-fields-conditional-router` | Directs by a JavaScript condition on the entity fields, e.g. `'[APPOINTMENTID]'.startsWith('A')`. | `entity-field-condition-router` (`field-condition` or `field-condition-res`, `router`), `default-router` |
| `optimization-event-router` ◆ | Filters optimization events. | `include-event` (`event-name`, `warn-level`), `filterName` |
| `message-changer-router` | Replaces the message with a fixed text. | `new-message`, `router` |
| `param-changer-router` ◆ | Adds or changes parameters of the Circulation context. | `param` (`name`, `value`), `router` |
| `entity-iterator-router` | Goes through a selection of appointments and passes on each item. | `listField`, `region-id`, `router`, `extractionKind`, `extractionParam` |
| `combined-appointment-router` | Passes on only the first appointment of a customer for a day. | `router` |
| `worksite-filter` | Passes the message on for each work site in a list; the work site identifier is placed in the context. | `include-entities`, `sql-connection`, `selectExtrefQuery` |
| `notification-appointment-filter-processor` | Searches for appointments, sets or blocks their notification status, and places them in the context. | `notification-status-to-set`, `notification-status-to-block` |
| `superset-pinning-filter-router` | For a batch of files, passes each file to `router`, then calls `nextRouter` after the last one. | `router`, `nextRouter` |
| `asynch-router` | Runs the router asynchronously. | `router`, `seconds-timeout`, `timeout-router`, `success-router`, `error-router` |
| `input-medium-trigger-router` | Triggers the scan of a file-type input medium. | `input-medium` |
| `lock-router` | Sets a lock and passes the message on if the resource is not already locked; otherwise calls `error-router`. | `resource-type`, `selector`, `router`, `error-router` |
| `modulo-counter-filter-router` ◆ | Passes on only one message out of N. | `modulo-integer`, `initial-count`, `count-by-entity` |
| `backup-replay-filter` | Replays the saved records that were not sent to the sending routers. | `replay-strategy`, `max-try-before-skip`, `application-filter`, `entity-kind-router` |
| `custom-filter-router` | Filter developed specifically for a project. | `class-name`, `router` |

## forward-router

The final result is TRUE in three cases:

* the router succeeded and there is no `success-router`;
* the router succeeded and `success-router` succeeded too;
* the router failed but `error-router` succeeded.

`result-router` receives the outcome of both processing steps and does not affect the result.

## routers-distributor

| Value of `method` | Behavior |
| --- | --- |
| (absent) | Distribution: each message is sent to a single router, in turn. If that router fails, the next one is tried. Useful for load balancing. |
| `COPY` | Duplication: the message is sent to all routers. The result is TRUE only if all of them succeed. |
| `COPY_WHENFAIL` | Sent to the first router; the following ones are used if it fails. |
| `COPY_WHILE_SUCCESS` | Accepted by the application; behavior is currently identical to `COPY`. |

Previous: [Listeners](listeners.md)
Next: [Processors](processors.md)

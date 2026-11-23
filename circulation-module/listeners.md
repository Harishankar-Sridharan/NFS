---
description: "Internal and external Circulation listeners, the status transition filter, and the filters of the appointment listener."
---

# Listeners

A listener is the starting point of a processing chain. Listeners are declared in the `listeners` section of a block.

## Internal listeners (inside-listeners)

An internal listener reacts to an event in Nomadia Field Service.

| Tag | Reacts to | Main parameters |
| --- | --- | --- |
| `appointment-listener` | Creation, modification, and deletion of appointments, once validated. | `router`, `status-transition-filter`, `operation-mode`, `context`, `before-validation`, `allow-planning-updates-only`, `allow-detail-updates-only`, `notification-status-transition-filter` (see below) |
| `customer-listener` | Creation, modification, and deletion of customers. | `router`, `operation-mode`, `before-validation` |
| `unavailability-listener` | Events on unavailabilities. | `router`, `operation-modes`, `status-transition-filter`, `unavailability-types`, `before-validation` |
| `calendar-listener` ◆ | Calendar events other than appointments and unavailabilities. | `router`, `filter` |
| `reference-listener` ◆ | Events on reference data. | `router`, `filter`, `before-validation` |
| `optimization-listener` | Events of the optimization module (e.g., start, end). | `router` |
| `instant-inside-listener` | Time scheduled by a trigger; starts a standalone processor (batch export, etc.). | `router`, `instant-trigger` |
| `application-event-log-listener` | Writes to the application event log. | `kinds` (event type codes separated by ";", e.g., 330 = import\_error), `codes`, `send-counter-reinit-flag` |
| `web-service-listener` | Calls to the Nomadia Field Service web services. | `event-name` (`BEFORE_WSMETHOD_START` or `AFTER_WSMETHOD_END`), `wsPath`, `wsMethod` (POST, GET, PUT, PATCH, DELETE), `locale` |
| `application-message-listener` | Application messages. | `status-filter` (0 sent, 1 draft, 2 read, 3 reply, 4 acknowledged), `emergency-filter`, `confidential-filter`, `expect-reply-filter`, `message-filter`, `senders-filter`, `receivers-filter` |
| `application-start-listener` | Application startup and shutdown. | `codes` (e.g., 200 successful startup, 201 failure), `format` |
| `agenda-marker-listener` | Agenda markers. | `kinds` (0 start of day, 1 end of day, 6 on the way, 7 on site, 8 completed, 9/10 sector entry/exit, etc.), `types`, `status`, `operation-modes` |

## Status transition filter

The `status-transition-filter` tag of an appointment listener limits the events passed on according to the status change. It contains a list of rules separated by commas. Each rule has the form `original_status:new_status:decision`:

* `decision` is `1` (pass on) or `0` (ignore);
* `*` stands for all statuses;
* `#` (in the new status) means "same status as the original".

Rules are evaluated in order: the last matching rule wins. If no rule matches, the event is passed on.

| Filter | Effect |
| --- | --- |
| `21:21:0,6:6:0` | Passes everything on, except modifications to Requested (21) or Suspended (6) appointments that do not change status. |
| `*:*:0,*:31:1` | Passes on only the events after which the appointment is Confirmed (31). |
| `*:#:0` | Passes on only status changes. |
| `*:*:0,*:31:1,31:*:1` | Passes on the transitions to and from Confirmed. |

The appointment status codes are listed in [Appointment statuses](appointment-statuses.md).

## Other appointment listener filters

| Tag | Role | Values |
| --- | --- | --- |
| `operation-mode` | Limits to the listed event types (separated by ";"). | 0 general, 1 status change, 2 creation, 3 modification, 4 deletion |
| `context` | Limits to the listed originating contexts (name or code, separated by ";"). | 0 OtherUnknown, 10 OnUserAcknowledge, 20 OnBackground, 30 OnSchedulingBatch, 50 OnPeriodicRequestGeneration, 80 call from the mobile application, 400 OnImport, 500 OnWebService |
| `allow-planning-updates-only` | For a modification, passes on only if it changes the planning. | `true` / `false` |
| `allow-detail-updates-only` | For a modification, passes on only if it creates, deletes, or modifies an appointment detail. | `true` / `false` |
| `before-validation` ◆ | Listens to events before they are validated. | `true` / `false` |
| `notification-status-transition-filter` ◆ | Filters on notification status transitions, same syntax as `status-transition-filter`. | triplets |

## External listeners (outside-listeners)

### outside-listener

Listens to messages arriving on an input medium and passes them to a router. If the router returns FALSE, the listener returns FALSE to the medium, which keeps the message for later processing.

| Tag | Role |
| --- | --- |
| `input-medium` | Medium listened to. |
| `router` | Router that receives the message. |
| `default-unmarshaller` | Transformer that decodes the message (optional). |
| `timeout` | Maximum age of the message, in minutes. Enables `timeout-router` and `diagnostic-router`. |
| `timeout-router` | Called when the router has failed and the message is older than `timeout` (file creation date, JMS timestamp, etc.). |
| `success-if-timeout-successes` | Default `true`: the message is considered processed if `timeout-router` succeeds. When `false`, only the result of the first router counts. |
| `diagnostic-router` | Called in the same case as `timeout-router`, after it. It receives a diagnostic of the error (not the original message), for example to write it to a log. If it fails, the listener returns FALSE. |

`timeout-router` and `diagnostic-router` are used only if `timeout` is set.

### bulk-outside-listener (deprecated)

Splits a message into sub-messages (`cursor-factory`) and passes them on one by one, with `report-router`, `error-router`, and `success-router`. This listener is deprecated: to import a CSV or XML file line by line, use an `outside-listener` combined with `exchange-records-csv-processor` or `exchange-records-xml-processor`, which produce the report, errors, and successes themselves.

## JMS connection listener (connection-listeners)

`jms-connection-listener` monitors a JMS connection (`jms-connection-to-listen`) and calls `on-deconnection-router` on disconnection, or `on-reconnection-router` on connection and on every reconnection. The event contains no message: use `message-changer-router` to create one.

Previous: [Circulation file reference](circulation-file-reference.md)
Next: [Filtering routers](filtering-routers.md)

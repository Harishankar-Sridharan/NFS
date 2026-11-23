---
description: Codes of the appointment statuses that you can use in Circulation status filters.
---

# Appointment statuses in Circulation

You can use these codes in status filters (`status-transition-filter`, `include-status`).

| Code | Label in Nomadia Field Service | Meaning |
| --- | --- | --- |
| 0 | Unknown | Unknown status. |
| 21 | Requested | Unscheduled request, to be scheduled (batch, real time, or manual). |
| 2 | Planned | Scheduled; can be moved and reassigned. |
| 28 | Accepted | Scheduled; can be moved but not reassigned to another resource. |
| 30 | Booked | Scheduled; can no longer be moved but can be reassigned. |
| 31 | Confirmed | Scheduled; can be neither moved nor reassigned. |
| 32 | Subcontracted | Entrusted to a subcontractor. |
| 3 | Completed | Appointment completed. |
| 6 | Suspended | To be rescheduled manually; ignored by optimization. |
| 10 | Abandoned | Appointment cancelled. |
| 40 | Logged | Copy that keeps a previous state of the appointment. |

For the meaning of the statuses in the application, see [Understand appointment statuses](../introduction/appointment-statuses.md).

<!-- REVIEW: "Logged" (French "Journalisé", code 40) and "Unknown" (code 0) have no equivalent in the English status list; check the labels. -->
<!-- REVIEW: the English lifecycle diagram (en_integration_appointment_lifecycle.png) also shows code 33 (Moved), 35 (Unplanned), 12 (Unscheduled) and 9 (Ignored), which are not in the French table; they are not added here. All codes in the table match the diagram (21, 6, 2, 28, 30, 31, 3, 10, 32). -->

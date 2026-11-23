---
description: "Mapping between the terms and objects of the former Circulation documentation and the current version."
---

# Mapping to the former documentation

This table helps you move from the former Circulation documentation to the current one.

| Former documentation | Current version |
| --- | --- |
| Appointment (French "Rendez-vous") | Appointment (French "Intervention") |
| Status 6 "Unscheduled" | Suspended |
| Status 10 "Cancelled" | Abandoned |
| Status 40 "Historized" | Logged |
| `appointment-request-receiver`, `reference-data-receiver` | Removed. Imports: `exchange-records-csv-processor`, `exchange-records-xml-processor`, `csv-record-processor`, `sql-importer-processor` |
| Former services processor | `gss-services-processor` |
| `bulk-outside-listener` | Deprecated: `outside-listener` + `exchange-records-csv-processor` |
| Manual copy of `circulation_config.xml` after import | No longer needed: the import replaces the file on the server |
| Plain-text passwords in the file | `${vault:…}` references to the vault |

<!-- REVIEW: first row: French "Rendez-vous" and "Intervention" both translate to "appointment" in the English terminology, so the row loses its meaning; the French labels are kept in parentheses. -->
<!-- REVIEW: status labels "Unscheduled", "Cancelled", "Historized" are literal translations of the former French labels (Déplanifié, Annulé, Historisé); the current labels follow appointment-statuses.md (Suspended, Abandoned, Logged). -->

Previous: [Appointment statuses in Circulation](appointment-statuses.md)

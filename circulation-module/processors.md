---
description: "Internal and external Circulation processors, dynamic parameters of SQL queries, CSV export options, and notification recipients."
---

# Processors

A processor (processing router) ends the chain. Processors are declared in the `routers` / `processor-routers` section of a block.

## Internal processors (inside-processors)

An internal processor acts inside Nomadia Field Service.

| Tag | Role | Main parameters |
| --- | --- | --- |
| `exchange-records-csv-processor` | Reads a CSV file and imports each record; produces an overall report, the errors, and the successes. | `separator`, `textDelimiter`, `valueListSeparator`, `dateFormat`, geocoding, `dictionary`, `report-router`, `error-router`, `success-router` |
| `exchange-records-xml-processor` | Same role for an XML document in which each node (`tagRecordName`, default `ROW`) is a record. | same |
| `csv-record-processor` | Imports CSV records passed line by line; the entity type is inferred from the column names. | `separator`, `textDelimiter`, `mode-of-import` (`STANDARD`, `UPDATEONLY`, `INSERTONLY`), geocoding |
| `sql-importer-processor` | Imports the records returned by a query on an external database (see below). | `sql-connection`, `select-clause`, `mode-of-import`, `dictionary`, `error-router`, `report-router`, `ignore-area-lock` |
| `sql-script-processor` | Runs a SQL script on an external database. | `sql-connection`, `sql-script` or `sql-script-file-path`, `command-delimiter`, `auto-commit` (default `false`), `stop-on-error` (default `true`), `error-router` |
| `batch-optim-processor` | Starts an existing optimization, identified by its name. | `optim-name`, `beginDate`/`endDate` (YYYY/MM/dd), `beginDateFromToday`, `endDateFromBeginDate`, `duration` (minutes), `isWaitingForEnd` (default `false`) |
| `gss-services-processor` | Calls an internal service on the XML data received and returns the result. | `service-name`: `geocoding`, `routing`, `mileage`, `itipdf`, `storepictrel`; `service-param` |
| `command-processor` | Runs a system command on the server. | `full-path`, `argument` |
| `periodic-customer-visit-generator` ◆ | Generates the periodic customer visits. | `area-extref`, attributes `T0-weekDay`, `T0-fromToday`, `T1-fromT0`... |
| `mission-getter` ◆ | Retrieves the roadmaps, missions, or operations. | `kind` (`ROADMAP`, `MISSION`, `OPERATION`), `days-range`, `include-status`, `areaid`, `teamid` |
| `route-corrector-processor` ◆ | Recalculates the route distances. | `beginDateFromToday`, `endDateFromBeginDate` |
| `locker` / `unlocker` | Sets / releases a lock on a resource. | `resource-type`, `selector` |
| `custom-inside-processor` | Custom processing developed for a project. | `class-name`, `parameter` |

The geocoding parameters common to the import processors are `geocoding-tolerance-type`, `geocoding-min-score`, and `ungeocoded-default-worksite` (the work site used for addresses that are not geocoded). They follow the same logic as the [Import a CSV file](../imports-and-exports/import-a-csv-file.md) function in the application.

## Dynamic parameters of SQL queries

The queries of `sql-importer-processor` and `sql-script-processor` can contain parameters that are replaced at run time with values from the Circulation context.

| Syntax | Replacement |
| --- | --- |
| `:nom` | Replaced with the value of the context parameter `nom`, between apostrophes. Recommended form. |
| `nom=?` | Replaced with `nom='value'` if a parameter `nom` exists in the context. The `?` is not positional. |

| Parameter | Value | Provided by |
| --- | --- | --- |
| `:AREAID` | External reference of the region. | Optimization event, or region parameter passed |
| `:OPTIMIZATIONSTARTDATE` / `:OPTIMIZATIONENDDATE` | Start / end of the optimized period (YYYY-MM-DD). | Optimization event |
| `:WORKSITEID` / `:WorkSites.ids` | External reference of the site, or list of sites (list between parentheses). | Optimization event or parameter passed |
| `:Resources.ids` | External references of the optimized resources (list between parentheses). | Optimization event |
| `:LastImportedDate` | Date of the last import run by this processor (format `yyyy-MM-dd HH:mm:ss.sss`). Initial value: the day before. | Stored by Nomadia Field Service for each processor; restored if the import fails |
| Any other `:nom` | Value of the parameter with the same name. | For example, a parameter of a received HTTP request |

Example of an incremental import: read only the rows modified since the last import (SQL Server).

```
select * from exch_APPOINTMENT

where DATEDIFF(SECOND, lastUpdate, CONVERT(datetime, :LastImportedDate, 121)) < 0
```

{% hint style="warning" %}
The values are inserted as is, between apostrophes, in the query. Do not feed a SQL query with HTTP parameters that come from an uncontrolled source.
{% endhint %}

## External processors (outside-processors)

An external processor produces an output (file, email, web call...).

| Tag | Role | Main parameters |
| --- | --- | --- |
| `simple-medium-sender` | Writes the message to an output medium. If the write fails, it retries. | `output-medium`, `marshaller`, `number-reattempt` (default 10), `delay-reattempt` (default 500 ms) |
| `csv-record-export-processor` | Exports entities in CSV format to an output medium. | `listField`, `entity-name`, `dictionary`, `export-only-when-records`, `backup-medium`, format options (see below) |
| `sqlquery-to-csv-export-processor` | Exports the result of a SQL query in CSV. | `sql-query` or `sql-query-file-name`, `export-only-when-records`, `output-medium` |
| `merging-records-medium-sender` | Merges several CSV files into one CSV file, an Excel workbook with several tabs, or a ZIP archive. | `merge-mode` (`CSV`, `XLSX`, `ZIP`), `output-medium`, `charset-name` |
| `sql-exporter-processor` | Writes entities to an external table. | `sql-connection`, `listField`, `table`, `action` (see below), `dictionary` |
| `sql-pinned-exporter-processor` ◆ | Exports to an external table, flagging the exported items, then notifies. | `pin-table`, `router`, `notification-router` |
| `send-entities-processor` | Builds a JSON, XML, or SOAP request with the fields of an entity from the context, generally sent to a web service. | `listField`, `requestFormat` (`json`, `xml`, `soap`), `ws-key`, `ws-user`, `ws-password`, `output-medium` |
| `appointment-notifier` | Composes a message (email, calendar invitation) from an appointment. | `dest`, `msg` or `msg-from-template-resource` or `msg-from-report-template-id`, `msg-subject`, `ical-*`, `attachment`, `output-medium` |
| `unavailability-notifier` | Same principle for an unavailability (recipient: the resources concerned). | `dest` (`RESOURCE`), `msg`, `ical-*`, `output-medium` |
| `application-message-notifier` | Same principle for an application message. | `dest` (`SENDER`, `RECEIVER`, suffixes `_CC` / `_BCC`), `msg` |
| `circulation-context-notifier` ◆ | Composes a message from the Circulation context. | `dest`, `msg`, `output-medium` |
| `mission-sender` ◆ | Sends their missions to the resources. | `kind`, `operation` (`CREATE`, `UPDATE`, `DELETE`, `CLEARALL`), `days-range`, `include-status` |

### CSV export format options

| Attribute | Role | Default |
| --- | --- | --- |
| `separator` | Field separator. | `,` |
| `textDelimiter` | Text delimiter (quote character). | `"` |
| `valueListSeparator` | Separator of the lists of values within a field (different from `separator`). | `;` |
| `dateFormat` / `timeFormat` | Format of dates and times. | `yyyy/MM/dd` / `HH:mm` |
| `durationAsTimeFormat` / `durationAsHoursFormat` | Export durations in time format or in hours (otherwise in minutes). | `false` |
| `extractionKind` | Scope exported when the processor is not triggered by an entity listener: `ALL` (everything) or `LASTUPDATED` (most recently created or modified). | `LASTUPDATED` |
| `extractionParam` | For `LASTUPDATED`: number of days inspected. | `1` |

### Actions of sql-exporter-processor

|  |  |
| --- | --- |
| `action` | Effect |
| `UPDATE_INSERT` (default) | Updates the row with the same external identifier, otherwise inserts it. |
| `UPDATE` | Updates only. |
| `INSERT` | Inserts only. |
| `DELETE` | Deletes the rows of the exported identifiers. |
| `DELETEALL` | Deletes all rows. |

### Recipients of appointment notifications (dest)

Several recipients can be separated by commas or repeated. Suffix `_CC`: copy; suffix `_BCC`: blind copy. An email address entered as is is a direct recipient.

| Value | Recipient |
| --- | --- |
| `APP_RESOURCES` | Resources assigned to the appointment. |
| `APP_LEADER_RESOURCE` | Assigned leader resource. |
| `APP_REQUIRED_RESOURCES` / `APP_WISHED_RESOURCES` | Required / wished resources. |
| `APP_VALIDATION_RESOURCE` | Resource that validated the appointment. |
| `APP_SUBCONTRACTOR` | Subcontractor contacts. |
| `APP_MAIN_CONTACT` / `APP_SECONDARY_CONTACT` / `APP_CONTACTS` | Main contact / secondary contacts / all customer contacts. |
| `APP_CUSTOMER_MAIN` | Main address of the customer. |
| `APP_CUSTOMER_ORDERER` | Requesters of the customer. |

The texts (`msg`, `msg-subject`...) are resource names from the `notifier.properties` file, which can contain exchange model fields between square brackets, for example `[DESCRIPTION]`.

Previous: [Filtering routers](filtering-routers.md)
Next: [Mediums](mediums.md)

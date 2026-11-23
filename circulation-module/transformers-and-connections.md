---
description: "Circulation transformers and shared connections."
---

# Transformers and connections

## Transformers (transformers)

A transformer converts data to text (or the reverse), splits a message, or translates field names. You declare it by the name of the class to use (`by-class-appt-marshaller`, `by-class-appt-unmarshaller`). The available values are the following (prefix `com.geoconcept.schedule.logic.circulation.impl.`):

| Value of `classname` (without the prefix) | Usage |
| --- | --- |
| `PseudoMarshaller` / `PseudoUnmarshaller` | Pass the text on as is. Use by default. |
| `appointment.AppointmentXMLMarshaller` | Appointment in XML, at the end of a chain started by an appointment listener. |
| `appointment.ExtrefAppointmentXMLMarshaller` | Appointment in XML by external reference. |
| `appointment.AnnouncedAppointmentXMLMarshaller` ◆ | Announced appointment in XML. |
| `DiagnosticDataMarshaller` / `DiagnosticDataXMLMarshaller` / `DiagnosticDataMailMarshaller` | At the end of a `diagnostic-router` chain. |
| `ForwardResultDataMarshaller` / `ForwardResultDataXMLMarshaller` | At the end of a `result-router` chain of a `forward-router`. |

The XML versions produce a document in the `circulation-result` format (see [Circulation result format](circulation-result-format.md)).

* `line-by-line-cursor-factory` splits a text into lines; `ignore-first-line` lets you skip the header line.
* `dictionaries`/`dictionary` defines a mapping table between external field names (`outsideName`) and exchange model names (`insideName`), which import and export processors can use (`dictionary`).

## Connections (connections)

| Tag | Role | Main parameters |
| --- | --- | --- |
| `sql-connection` | Connection to an external database, required by the SQL processors. | `driver`, `connectionString`, `user`, `password`, `synchronized` (default `true`: only one processor at a time), `isolation` |
| `mail-session` | Mail server. | `host`, `user`, `login`, `password`, `from`, `store-protocol`, `transport-protocol`, `use-ssl`, `use-tls` |
| `http-connection` | Reusable HTTP connection, including to obtain an access token. | `verb`, `url`, `user`, `password`, `content-type`, `authorization`, `header`, `data`, `custom-class-name` |
| `root-path-connection` | Common root path: the relative paths of file mediums are appended to it. | `path` |
| `jms-connection` | JMS connection. | `factory-jndi-name`, `reconnection-delay` |

Reference the accounts, passwords, connection strings, and URLs of these connections in the vault (see [Secure credentials with the vault](secure-credentials-with-the-vault.md)).

Previous: [Mediums](mediums.md)
Next: [Triggers and switches](triggers-and-switches.md)

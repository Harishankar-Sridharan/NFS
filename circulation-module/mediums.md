---
description: "Input and output mediums of Circulation, parameters of the monitored directories, and the names of the files produced."
---

# Mediums

A medium is an input or output channel: directory, SFTP/FTP, HTTP, JMS, mailbox, and so on. Mediums are declared in the `mediums` section of a block.

## Input mediums (input-mediums)

| Tag | Role | Main parameters |
| --- | --- | --- |
| `directory-input-medium` | Monitors a directory: each file is a message. | see below |
| `url-input-medium` | Same role on an FTP or SFTP server. | same parameters (selectors `addedFiles`, `allFiles`, `filesList`), `url-trigger`, `sftp-private-key-file-location` |
| `http-input-medium` | Publishes a Circulation URL (see [Receive HTTP messages](receive-http-messages.md)). | `name`, `synch` (default `true`) |
| `mailbox-input-medium` | Polls a mailbox: each email or attachment is a message. | `mail-session` or `jndi-name`, `folder` (default `INBOX`), `cron-periodicity`, `handle-raw`, `handle-attachement`, `handle-inline` |
| `jms-input-queue` | Reads a JMS queue. | `jndi-name`, `jms-connection`, `acknowledge-mode` |
| `storage-queue-input-medium` ◆ | Reads a cloud storage queue and activates a listener. | `cron-periodicity`, `activable-listener`, `begin-ticket-status`, `end-ticket-status` |
| `backup-medium` | Backs up the exported records so that they can be replayed. | `backup-strategy` (`BACKUP_ONLY`, `BACKUP_THEN_SEND`, `BACKUP_THEN_SEND_WITH_LASTFAILURES`), `max-try-before-skip`, `max-backup-elements` |

### Parameters of directory-input-medium

| Tag | Role |
| --- | --- |
| `location` | Monitored directory (created if it does not exist). A relative path is possible with `root-path-connection`. |
| `message-selector` | Files taken into account at each scan (see the next table). Default: `allFiles`. |
| `trigger-files-list` | Keywords separated by "\|": all of them must match a file that is present to start processing, in the order of the keywords. Required with `filesList`. |
| `scan-time-interval` | Interval between two scans, in milliseconds. Do not combine with a trigger. |
| `directory-trigger` / `instant-trigger` | Trigger that drives the scans (see [Triggers and switches](triggers-and-switches.md)). Recommended when many directories are monitored. |
| `delete-on-success` | Deletes the file after successful processing. Default: `true`. |
| `nb-max-try` | Maximum number of attempts before giving up. Without a value: unlimited attempts. |
| `failure-trash-location` | Directory where abandoned files are moved. |
| `detected-backup-location` | Directory where a dated copy of each detected file is kept. |
| `contextualSubLocationPattern` | Subdirectory added according to the context, with fields of the exchange model (e.g. `[AREAID]`). |
| `charset-name` | Encoding used to read the files. |

### Values of message-selector

|  |  |
| --- | --- |
| `message-selector` | Files processed |
| `allFiles` (default) | All the files present at each scan. |
| `allFilesAlphabeticalOrder` | All the files, sorted by name. |
| `addedFiles` | Only the files added since the previous scan. |
| `filesList` | Batches of files defined by `trigger-files-list`. |
| `zipFile` | One ZIP archive at a time: it is decompressed and each file it contains is processed. |

Example of the `filesList` mode: keywords `gss_commandes|gss_clients|gss_absences_techniciens` and the following files present:

* `gss_commandes_05-06.csv` and `gss_commandes_06-06.csv`;
* `gss_clients_05-06.csv`;
* `gss_absences_techniciens_05-06.csv`.

Only the 05-06 batch is processed. The file `gss_commandes_06-06.csv` waits for new customer and absence files to arrive.

## Output mediums (output-mediums)

| Tag | Role | Main parameters |
| --- | --- | --- |
| `directory-output-medium` | Writes each message to a file in a directory. | `location`, `prefix`, `suffix` or `filename-pattern`, `root-path-connection`, `contextualSubLocationPattern` |
| `directory-output-medium-v2` | Same role with a choice of encoding. | same + `charset-name` |
| `url-output-medium` | Same role to an FTP or SFTP server. | same + `sftp-private-key-file-location` |
| `file-output-medium` | Appends messages to a single file (log). | `location`, `roll-size` (KB, archived beyond this size), `charset-name` |
| `mail-output-medium` | Sends an email; the body is produced by the transformer. | `mail-session` or `jndi-name`, `from`, `to`, `cc`, `bcc`, `subject`, `mime-type` |
| `mail-attachment-output-medium` | Sends an email with the message as an attachment. | `from`, `to`/`cc`/`bcc`, `dest`, `msg`, `msg-subject`, `filename-pattern`, `skip-sending-empty-attachments`, `headers` |
| `mail2sms-output-medium` | Sends an SMS through a provider's email gateway. | as for an email + `mail-domain-name` |
| `sms-output-medium` | Sends an SMS through a provider's HTTP interface. | `url`, `verb`, `resp-analyzer`, `query-params` |
| `all-my-sms-output-medium` ◆ | Sends an SMS through the AllMySMS service. | `clientcode`, `passcode` |
| `message-output-medium` | Creates an application message for Nomadia Field Service resources. | `from`, `dest`, `msg`, `publicationStartDate`, `publicationEndDate`, `ExpectReply`, `Confidential`, `Emergency` |
| `http-output-medium` | Sends the message as a POST; successful if the server responds 200. | `url`, `http-connection`, `http-init-connection` (obtaining a token) |
| `rest-output-medium` | Calls a REST service. | `url`, `verb`, `content-type`, `http-connection`, `http-init-connection`, `resp-analyzer`, `query-params` |
| `office-calendar-output-medium` ◆ | Updates an Office 365 calendar. | `verb` (`KIND_CREATE`, `KIND_UPDATE`, `KIND_DELETE`), Azure AD parameters |
| `storage-queue-output-medium` ◆ | Sends the result to a cloud storage queue. | `result-content-name`, `push-ticket-result` |
| `jms-output-queue` | Sends to a JMS queue (persistent messages). | `jndi-name`, `jms-connection` |
| `log` | Writes to the general application log. | `prefix` |

### Names of the files produced

Without `filename-pattern`, the name is built as follows: `[prefix][creation date and time][suffix]`. With `filename-pattern`, the following placeholders are replaced:

| Placeholder | Value |
| --- | --- |
| `{0}` | Creation date and time |
| `{1}` | Message identifier |
| `{2}` | Medium name |
| `{3}` | Source name (e.g. original file) |
| `{4}` | Line indicator (split messages) |
| `{5}` | Circulation context name |
| `{6}` | Random number |

Example: `result-{0}-{3}-{6}.csv`.

### Parameters of REST and SMS requests (var-marshaller)

| Value | Content of the parameter |
| --- | --- |
| `CIRC_MESSAGE` | Message received by the medium. |
| `CIRC_PARAM` | Exchange model field (given in `var-value`) of an entity of the context. |
| `RESOURCE_CIRC_PARAM` | Text of a `notifier.properties` resource (name in `var-value`) completed with the fields of the context entity. |
| `RESOURCE_MESSAGE` | Text of a `notifier.properties` resource. |
| `LOGIN`, `PASSWORD`, `PHONE`, `UNKNOWN` (SMS) | Account, password, recipient number, fixed value of `var-value`. |

Previous: [Processors](processors.md)
Next: [Transformers and connections](transformers-and-connections.md)

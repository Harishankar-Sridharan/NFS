---
description: Loading of the Circulation file at server startup, importing a new file, and loading report messages.
---

# Load a Circulation file

## Loading at server startup

At startup, Nomadia Field Service reads the Circulation file in the server parameters directory. The file name is set by the `circulation-config-file-name` server parameter (default value: `circulation_config.xml`). If this parameter is not set, no Circulation is started.

Loading follows the steps below. If an error occurs, Circulation stays stopped and the errors are displayed in the loading report.

![Loading of a Circulation file: server startup (circulation_config.xml) or file import (Circulation file) stops the running Circulation, then checks and builds (license, XML, vault, references). With no error, Circulation is started and a dated copy is kept in history; on import, the imported file replaces circulation_config.xml. On error, Circulation is not started and errors are shown in the report; on import, the file is rejected and the previous Circulation is restarted. Loading processes the blocks in file order.](../.gitbook/assets/en_circulation_loading.png)

{% hint style="warning" %}
A Circulation that is not started runs no exchange at all: no import, no export, no notification. Check the loading report after every restart and every import.
{% endhint %}

When Circulation did not start, a **Circulation file** box listing the errors is displayed on the Administration home page (**About Nomadia Field Service**).

![Circulation file box on the Administration home page showing the error banner "Circulation not started" because of an XML integrity error (French interface)](../.gitbook/assets/fr_accueil-administration-circulation-non-demarree-01.png)

*Note: This screenshot shows the French interface and will be replaced with an English capture.*
<!-- SCREENSHOT-TODO: capture in English | fr_accueil-administration-circulation-non-demarree-01.png | Circulation file box on the Administration home page (About Nomadia Field Service) with the "Circulation not started" error banner -->


## Import a new Circulation file

The import replaces the current configuration with a new file.

1. Prepare the file and check it with an XML editor that can validate it against the `circulation-config.xsd` schema (see [Circulation file reference](circulation-file-reference.md)).
2. Open `Administration > XML Files > Circulation file`, **Update** tab.
3. Select the Folder button and choose the file.
4. Select **Update**.
5. Read the loading report displayed below the form.

![Circulation file screen, Update tab, with the file selector, the Update button, and the report "The configuration is valid"](../.gitbook/assets/en_circulation_update_file.png)

### Result

* The message "Update completed" is displayed and the report indicates that the configuration is valid.
* The imported file replaces `circulation_config.xml` on the server: it is also used at the next restart. You no longer need to copy it to the server manually.
* A dated copy of the loaded file is kept next to it (history of loaded Circulation files), unless its content is identical to the last copy.

### If an error occurs

* The message "Error while importing the files!" is displayed with the error details.
* The file is rejected: the file in place is not modified and the previous Circulation is restarted.

The import is a full replacement, not an addition: all flows must be present in the imported file. During the import, the running Circulation is stopped, whatever the result.

<!-- REVIEW: the messages "Update completed" and "Error while importing the files!" are translated from French; check the exact English wording in the application. -->

## Loading report messages

| Message (excerpt) | Cause and action |
| --- | --- |
| Circulation not started because an XML integrity error was detected | The file is not valid XML (tag not closed, wrong nesting). Fix it, then validate it against the schema. |
| Circulation not started because an error occurred while reading the configuration | Unreadable file, unresolved vault reference, or error when starting an object. Read the details in parentheses. |
| Circulation not started because a parameter error occurred | Invalid parameter value. Fix the value shown. |
| Unable to find the circulation object '…' | The referenced identifier does not exist, is misspelled, or is declared in a following block. |
| DirectoryInputMedium … : trigger-files-list must also be present if message-selector is specified as "filesList" | Add `trigger-files-list` to the medium. |
| DirectoryInputMedium … : scan-time-interval must be empty or 0 if a trigger is specified | Do not use `scan-time-interval` with a trigger. |
| Unable to initialize the URLOutputMedium … with the path … | Incorrect output URL, or the remote server is unreachable at loading time. |
| Unknown field worker type / Unknown selector '…' in the switch '…' | Incorrect `resource-type` or `selector` value (see [Triggers and switches](triggers-and-switches.md)). |

<!-- REVIEW: the loading report messages are translated from the French application messages; check the exact English wording against the application. -->

[Previous: Prerequisites and access](prerequisites-and-access.md) | [Next: Monitor and control Circulation](monitor-and-control-circulation.md)

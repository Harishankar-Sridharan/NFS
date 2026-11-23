---
description: Key concepts, processing chain, and structure of the Circulation file.
---

# How Circulation works

## Key concepts

| Concept | Role | File section |
| --- | --- | --- |
| Listener | Starting point of a chain. Internal: reacts to an event in Nomadia Field Service (appointment modified, end of an optimization, and so on). External: reacts to a message received on an input medium. | `listeners` |
| Filtering router | Filters, routes, or completes the message, then passes it to another router. | `routers` / `filter-routers` |
| Processor (processing router) | Ends the chain. Internal: acts in Nomadia Field Service (import, optimization, and so on). External: produces an output (file, email, web call, and so on). | `routers` / `processor-routers` |
| Medium | Input or output channel: directory, SFTP/FTP, HTTP, JMS, mailbox, and so on. | `mediums` |
| Transformer | Converts data to text (or the reverse), splits a message, translates field names. | `transformers` |
| Connection | Shared parameters: JMS, mail server, SQL database, root path, HTTP connection. | `connections` |
| Trigger | Schedules a directory scan or a periodic processing. | `triggers` |
| Switch | Suspends a listener while a region is locked. | `interruptors` |
| Vault | Stores, in encrypted form, the credentials and access points referenced by the file. | **Vault** screen |

## Processing chain

All of Circulation works on the same principle: a listener captures an event or a message and passes it to a router. This router optionally passes it to other routers, until a processor performs the final processing.

![General principle of Circulation: input medium, listener, filtering, and processor in both exchange directions. In the external to Nomadia Field Service direction, an input medium (directory, SFTP, HTTP) feeds an external listener (outside-listener), then filtering routers, then an internal processor (import, optimization), which acts on NFS data. In the Nomadia Field Service to external direction, an NFS event feeds an internal listener (inside-listener), then filtering routers, then an external processor (export, notification), which writes to an output medium (file, mail, HTTP). A TRUE / FALSE result returns to the caller.](../.gitbook/assets/en_circulation_principle.png)

## Processing result

Each object tells its caller whether the message was processed correctly (TRUE) or not (FALSE). This result goes back up the chain in the opposite direction and lets the caller act. For example, a directory-type input medium keeps the file and retries its processing, then moves it to a rejection directory after the planned number of attempts (see Input mediums<!-- TODO-LINK: module-circulation/reference/mediums -->).

Some routers add extra data to this result (import report, generated file, and so on), which a result or report router can use.

## Blocks, identifiers, and references

* The file contains one or more blocks (`circulation-block`). How you split the file is up to you: blocks group the objects of the same flow.
* Each object has an identifier (`id`) that is unique across the whole file. Objects reference each other by this identifier.
* Blocks are loaded in file order: an object can reference the objects of its own block or of previous blocks, never those of following blocks.
* If a reference matches no object, Circulation does not start and the loading report displays "Unable to find the circulation object '…'".

<!-- REVIEW: the loading report messages are translated from French; check the exact English wording of the message against the application. -->

![Structure of the circulation_config.xml file: the circulation-config root contains one to n circulation-block elements, each of which can contain the optional sections listeners (inside, outside, connection-listeners), routers (filter-routers, processor-routers), mediums (input-mediums, output-mediums), transformers (marshallers, unmarshallers, cursor-factories, dictionaries), connections (jms, mail-session, sql, root-path, http), triggers (directory, url, instant-trigger), and interruptors (business-lock-interruptor).](../.gitbook/assets/en_circulation_file_structure.png)

All sections of a block are optional. A block can contain a free-text description, which is displayed in the configuration views.

[Previous: Circulation module](circulation-module.md) | [Next: Prerequisites and access](prerequisites-and-access.md)

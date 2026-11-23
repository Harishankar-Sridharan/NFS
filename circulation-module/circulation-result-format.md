---
description: "The circulation-result XML format of Circulation HTTP responses and diagnostic outputs."
---

# Circulation result format

The responses to Circulation HTTP calls and the outputs of the diagnostic and result XML transformers follow the `circulation-result.xsd` schema. A document contains one `router-result` element, all of whose tags are optional.

## Contents of router-result

| Tag | Content |
| --- | --- |
| `success` | `true` or `false`: was the message processed? |
| `error-explanation` | Text explanation of the error. |
| `error-code` | Error code (see the next table). |
| `message-info` | Information about the processed message: ID, creation date, medium name, carrier name, line number. |
| `briefs` | For batch processing: list of success, warning, or error reports. |
| `message` | Free message. |

## Error codes

| `error-code` | Meaning |
| --- | --- |
| `ERROR` | General error. |
| `PARSE_ERROR` | Error reading the received message. |
| `IMPORT_ERROR` | Error while importing the message. |
| `LOCK` | Processing impossible: listener interrupted by a lock. |

<!-- REVIEW: the French source table had an empty header row above the "error-code / Signification" row; the latter is used as the header here. -->

## Example

```
<circulation-result>
  <router-result>
    <success>false</success>
    <error-explanation>importInterventions is stopped because : "lock …"</error-explanation>
    <error-code>LOCK</error-code>
  </router-result>
</circulation-result>
```

Previous: [Triggers and switches](triggers-and-switches.md)
Next: [Appendices](appendices.md)

---
description: Publish a Circulation URL to receive messages over HTTP.
---

# Receive messages over HTTP

An `http-input-medium` medium publishes a Circulation URL of the form:

```
https://<serveur>/<application>/circulation/<name>
```

where `<application>` is the path of the Nomadia Field Service application (the one in the sign-in page URL) and `<name>` is the value of the `name` tag of the medium.

```
<http-input-medium>
  <id>http-import-interventions</id>
  <name>importInterventions</name>
</http-input-medium>
```

## How it works

* The message is sent in the body of a POST request. For a test, it can be passed in a GET request in the `message` parameter.
* The other request parameters are passed to the processing chain. For example, they can feed an SQL query (see Dynamic parameters of SQL queries<!-- TODO-LINK: module-circulation/reference/processeurs -->).
* The response is always an XML document in the `circulation-result` format (see circulation-result return format<!-- TODO-LINK: module-circulation/reference/format-circulation-result -->).
* By default (`synch` absent or `true`), messages received on the same URL are processed one after the other, while different URLs are processed in parallel. With `synch` set to `false`, messages on the same URL can be processed in parallel: reserve this mode for processing without side effects (geocoding, lookups).

To list and test the published URLs, see [Monitor and control Circulation](monitor-and-control-circulation.md).

By default, Circulation URLs require an authenticated Nomadia Field Service session. Access without authentication is controlled by the server parameter `circulation.http.listeners.openSecurity` (default `false`). Enable it only if network access to the server is controlled.

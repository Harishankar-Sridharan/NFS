---
description: View the current configuration, stop or start a listener, and use the delivered examples, HTTP listeners, and predefined export links.
---

# Monitor and control Circulation

## View the current configuration and control listeners

**Navigation:** `Administration > XML Files > Circulation file`, **View** tab

The **Current configuration** view presents the loaded Circulation in a readable form. For each listener, the **Start** and **Stop** buttons let you suspend or restart it without reloading the whole file, for example to temporarily block an import.

The **Download circulation_config.xml** button retrieves the file in service.

![Circulation file screen, View tab, showing the current configuration with a listener and its Stop button](../.gitbook/assets/en_circulation_view_configuration.png)

{% hint style="warning" %}
A stopped listener processes no message until it is restarted. Note any listener you stop so that you do not forget to restart it.
{% endhint %}

## Use the Circulation examples

**Navigation:** `Administration > XML Files > Circulation examples`

The screen lists the example files delivered with the application (CSV import, SQL export, notifications, web service calls, and so on). You can display or download each example to use as a starting point.

![Circulation examples screen with the list of example configuration files delivered with the application](../.gitbook/assets/en_circulation_examples_list.png)

{% hint style="warning" %}
Some delivered examples no longer comply with the current schema. Always validate an example against the schema before adapting it (see [Circulation file reference](circulation-file-reference.md)).
{% endhint %}

## Test the HTTP listeners of Circulation

**Navigation:** `Administration > CSV Files > Circulation Listeners`

The screen lists the HTTP URLs that Circulation currently listens to (`http-input-medium` mediums). You can also send them a test message, entered in **Message to post** (**Post message** and **Send params** buttons).

![Circulation HTTP listeners screen with the Post message and Send params buttons and the Message to post box](../.gitbook/assets/en_circulation_http_listeners.png)

To publish a URL of this type, see [Receive HTTP messages](receive-http-messages.md).

## Use the predefined export links

**Navigation:** `Administration > CSV Files > Predefined Export Links`

The screen offers links that call Circulation URLs, for example "Export appointments from the next four weeks for all regions". A link works only if Circulation declares the matching URL.

<!-- REVIEW: the Message to post label, the screen titles and the buttons were verified in the application. The example link text is translated from French; check it against the English UI. -->

[Previous: Load a Circulation file](load-a-circulation-file.md) | [Next: Secure credentials with the vault](secure-credentials-with-the-vault.md)

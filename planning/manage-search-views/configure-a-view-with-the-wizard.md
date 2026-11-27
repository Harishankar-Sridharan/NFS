---
description: >-
  Configure the filters, columns, actions, and display options for a MySearch
  view.
---

# Configure a view with the wizard

Administrator and user views use the same **Edit MySearch** window. The wizard has five steps: **Filters**, **Columns**, **Optional actions**, **Bulk actions**, and **Proceed**.

Move between steps with **Next** and **Previous**, or select the step name directly.

## Step 1: Filters

Choose the criteria that select appointments for the view.

1. In the category tree (**Identifiers**, **Address**, **Appointment**, **Customer**, **Dates/Times**, **Resources**, and more), select the fields to filter. Use the **Filter** field above the tree to search by field name.
2. Each selected field is added to the **Field / !NOT / Operator / Value / Hidden** table.
3. Select a row’s pencil icon to open the **Edit criterion** window.
4. Select the **Operator**, enter the **Value**, then select **OK**.
5. If needed, select **Hidden** to apply the criterion without showing it in results. Select **!NOT** to invert the criterion.

Available operators depend on the field: equals, between, less than, greater than, in, like, contains, is null, and not null. Some fields accept only one operator. For some fields, **!NOT** is marked as unsupported.

![Edit criterion window for the Status field with the Scheduled and Confirmed values (French interface)](../../.gitbook/assets/fr_assistant-critere-etat-01.png)

*Note: This screenshot shows the French interface and will be replaced with an English capture.*
<!-- SCREENSHOT-TODO: capture in English | fr_assistant-critere-etat-01.png | Edit criterion window for the Status field with the Scheduled and Confirmed values selected -->

| Field type                     | Value entry                                                                                                                                                                                                                                                                             |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Date                           | Relative value from today: days, for example **5** for five days from now, **-4** for four days ago, or **0** for today; weeks, for example **We1**; or weeks and days, for example **W1D2**. You can also enter a fixed date in **dd/mm/yyyy** format. The window provides input help. |
| Time, duration                 | Use **HH:mm** format.                                                                                                                                                                                                                                                                   |
| Value list, such as Status     | Select one or more values. Remove **--All--** to keep only the selected values.                                                                                                                                                                                                         |
| List without predefined values | Separate values with **commas**.                                                                                                                                                                                                                                                        |

![Edit criterion window for a date field with input help for relative values (French interface)](../../.gitbook/assets/fr_assistant-critere-date-01.png)

*Note: This screenshot shows the French interface and will be replaced with an English capture.*
<!-- SCREENSHOT-TODO: capture in English | fr_assistant-critere-date-01.png | Edit criterion window for a date field showing the input help for relative values -->

Use the arrows on each row to change the criterion order. Use the bin to remove a criterion.

![Filters step with two criteria, Status and From (French interface)](../../.gitbook/assets/fr_assistant-filtres-01.png)

*Note: This screenshot shows the French interface and will be replaced with an English capture.*
<!-- SCREENSHOT-TODO: capture in English | fr_assistant-filtres-01.png | Filters step of the wizard with two criteria, Status and From date -->

{% hint style="warning" %}
At least one criterion is required. Otherwise, the message “There must be at least one criterion” appears.
{% endhint %}

## Step 2: Columns

Choose the fields shown in the results table.

1. In the tree, select the fields to display. They are added to the **Selected columns** list.
2. Select a column and use the buttons below the list to move it: first, up, down, last, or remove.

![Columns step with five selected columns (French interface)](../../.gitbook/assets/fr_assistant-colonnes-01.png)

*Note: This screenshot shows the French interface and will be replaced with an English capture.*
<!-- SCREENSHOT-TODO: capture in English | fr_assistant-colonnes-01.png | Columns step of the wizard with five selected columns -->

The column order also defines the CSV export order.

{% hint style="warning" %}
At least one column is required: “There must be at least one column.”
{% endhint %}

## Step 3: Optional actions

Enable the actions available on each results row: **Selection list**, **Appointment basket**, **Map**, **Calendar**, **Schedule appointment**, and **Tracking**. All actions are enabled by default except **Tracking**.

![Optional actions step with the switches for the row actions (French interface)](../../.gitbook/assets/fr_assistant-actions-facultatives-01.png)

*Note: This screenshot shows the French interface and will be replaced with an English capture.*
<!-- SCREENSHOT-TODO: capture in English | fr_assistant-actions-facultatives-01.png | Optional actions step of the wizard with the switches for the row actions -->

## Step 4: Bulk actions

Enable the bulk actions available below the results list. They are grouped into three categories:

* **Edit** actions, enabled by default: **Move dates**, **Edit arrival times**, **Edit resources**, **Edit skills**, **Edit priority**, **Change requested manpower**, **Edit work site**, **Edit additional data**, and **Edit duration**. Only **Edit with appointment** is disabled by default.
* **Status change** actions, disabled by default: unschedule, unconfirm, revive cancelled appointments, or set the status to **Requested**, **Suspended**, **Cancelled**, **Accepted**, **Reserved**, **Confirmed**, or **Completed**.
* **Other actions**: **Schedule** is enabled by default. **Subcontract** and **Announce** are disabled.

![Bulk actions step, Edit category (French interface)](../../.gitbook/assets/fr_assistant-actions-masse-01.png)

*Note: This screenshot shows the French interface and will be replaced with an English capture.*
<!-- SCREENSHOT-TODO: capture in English | fr_assistant-actions-masse-01.png | Bulk actions step of the wizard, Edit category -->

![Bulk actions step, Status change and Other actions categories (French interface)](../../.gitbook/assets/fr_assistant-actions-masse-02.png)

*Note: This screenshot shows the French interface and will be replaced with an English capture.*
<!-- SCREENSHOT-TODO: capture in English | fr_assistant-actions-masse-02.png | Bulk actions step of the wizard, Status change and Other actions categories -->

{% hint style="info" %}
A user can use a bulk action only when it is enabled here and they have the required permission.
{% endhint %}

## Step 5: Proceed (display options)

| Field                    | Purpose                                                                                                                  |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| **Name**                 | View name, shown in the menu and as the list title. Required for a user view.                                            |
| **Result list max size** | Maximum number of rows displayed. The default is **300**.                                                                |
| **Sort list**            | Initial list sort order. Keep the default value, **0,0**, unless needed.                                                 |
| **Tooltip**              | Help text shown on hover.                                                                                                |
| **Show counter**         | Shows the view as a counter card on the home screen. It displays the **Counter name** and **Counter icon** fields.       |
| **Hide counter value**   | For user views only. Shows the card without the appointment count. It is enabled by default when you enable the counter. |

![Proceed step with the view name and the counter enabled (French interface)](../../.gitbook/assets/fr_assistant-proceder-01.png)

*Note: This screenshot shows the French interface and will be replaced with an English capture.*
<!-- SCREENSHOT-TODO: capture in English | fr_assistant-proceder-01.png | Proceed step of the wizard with the view name and the counter enabled -->

**Counter icon** offers seven icons: **counter**, **account**, **alert**, **chart\_pie**, **flag**, **format\_list\_bulleted**, and **message\_alert**.

![List of icons available for the counter (French interface)](../../.gitbook/assets/fr_assistant-icones-counter-01.png)

*Note: This screenshot shows the French interface and will be replaced with an English capture.*
<!-- SCREENSHOT-TODO: capture in English | fr_assistant-icones-counter-01.png | Counter icon drop-down list on the Proceed step showing the seven icons -->

## Save and close

1. Select **Save changes**. When creating a view, this button appears only on the **Proceed** step. When editing, it is available on every step.
2. The **MySearch was created successfully.** or **MySearch was saved successfully.** message confirms the operation.
3. Close the window with the cross in the upper-right corner.

![Confirmation message after saving a view (French interface)](../../.gitbook/assets/fr_assistant-succes-01.png)

*Note: This screenshot shows the French interface and will be replaced with an English capture.*
<!-- SCREENSHOT-TODO: capture in English | fr_assistant-succes-01.png | Confirmation message displayed after saving a MySearch view -->

* If a criterion, column, or name is missing, the wizard returns to the step that needs correction.
* If you close the window without saving, the application asks you to confirm.

## Points to note

* When editing a view for the first time, entering a **Tooltip** can clear the **Name** and **Counter name**. Check both fields before saving. This is a known issue.
* When creating a view, the window title shows “Edit MySearch - undefined” until you save the view.
* **Result list max size** limits the number of rows. An exclamation mark next to pagination means that the limit is reached.

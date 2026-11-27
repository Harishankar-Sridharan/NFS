---
description: >-
  Build custom appointment lists (MySearch) and choose which ones appear on the
  home screen.
---

# Manage search views

The view manager lets you create custom lists, called **MySearch** (**MaRecherche** in the French interface). Each list can display appointments that meet your chosen criteria.

For each view, you can define:

* The filters used to select appointments.
* The columns and their order.
* Available row actions (map, agenda, scheduling, and so on) and bulk actions.
* Options such as the list name, maximum results, and the home-screen counter.

Once saved, the view appears in the **Appointments** menu and opens in one click, without re-entering the search criteria.
<!-- REVIEW: menu label **Appointments** translated from FR **Rendez-vous** -->

### The two view types

|                         | Administrator view (general MySearch) | User view                        |
| ----------------------- | ------------------------------------- | -------------------------------- |
| **Who it is for**       | Shared by all users who have the access right to the relevant MySearch | Personal: visible only to the user who created it |
| **Tab**                 | **General searches**                  | **User**                         |
| **Creation**            | 15 fixed slots (MySearch 1 to 15) that you configure | Free, with **Add a search** in MySearch     |
| **Copy or delete**      | No. Reconfigure the slot.             | Yes. Use **Copy** or **Delete**. |
| **Name**                | Optional (otherwise "Appointment list of MySearch N")                              | Required                         |
<!-- REVIEW: default name translated from FR "Liste des rendez-vous de MySearch N" -->
| **Required permission** | `1445`                                | `1446`                           |

### Prerequisites

The following permissions control access to view management. They are in the **Callcenter** family and are assigned to users by the application administrator.

| Permission       | Description                                                     | Access                                                                             |
| ---------------- | --------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `1445`           | Allows editing application view customizations.                 | **General searches**, **Unavailabilities**, and **Projects**. Administrator views. |
| `1446`           | Allows creating, editing, and viewing user view customizations. | **User** tab. Personal views.                                                      |
| `1433`           | Allows editing view customizations.                             | Displays **Edit MySearch**.                                                        |
| `1330` to `1344` | Access to appointment MySearch lists.                           | Appointment MySearch lists. View MySearch N (1 to 15) in the menu. One permission per MySearch. |
| `1352` to `1356` | Access to unavailability MySearch lists.                        | Unavailability MySearch lists (1 to 5). Same principle, one permission per MySearch. |

{% hint style="info" %}
The **View managers** menu appears only with permission `1445` or `1446`. Only users with permission `1446` can access the **User** tab. A user who has only permission `1446` sees only the **User** tab.
{% endhint %}

### Access the view manager

1. Go to **Planning**.
2. Open the **Planning** menu.
3. Scroll to the bottom of the menu and select **View managers**.
4. Choose the relevant module and entry.

![View managers entry at the bottom of the Planning menu (French interface)](../../.gitbook/assets/fr_gestionnaire-vues-menu-01.png)

*Note: This screenshot shows the French interface and will be replaced with an English capture.*
<!-- SCREENSHOT-TODO: capture in English | fr_gestionnaire-vues-menu-01.png | Bottom of the Planning menu showing the View managers entry -->

The page opens on the tab that matches your permissions.

### Available tabs

| Tab                  | Content                                              | Permission | Default views    |
| -------------------- | ---------------------------------------------------- | ---------- | ---------------- |
| **General searches** | General MySearch lists, alerts, and status searches. | `1445`     | MySearch 1 to 15 |
| **User**             | Personal appointment views.                          | `1446`     | —                |
| **Unavailabilities** | Unavailability MySearch lists.                       | `1445`     | MySearch 1 to 5  |
| **Projects**         | Project views.                                       | `1445`     | —                |

![General searches tab of the view manager listing MySearch 1 to 15 with the Home page column (French interface)](../../.gitbook/assets/fr_gestionnaire-vues-01.png)

*Note: This screenshot shows the French interface and will be replaced with an English capture.*
<!-- SCREENSHOT-TODO: capture in English | fr_gestionnaire-vues-01.png | View manager, General searches tab, with MySearch 1 to 15 and the Home page column -->

The **General searches** tab is the one that opens by default (permission `1445`). Below the 15 MySearch lists, it also lists **Appointment alerts** and the status searches (**Requested appointments**, **Search scheduled appointments**, **Accepted appointments**, and so on). You can edit these searches with the pencil icon, but their **Home page** checkbox cannot be changed.

<!-- REVIEW: labels **Appointment alerts**, **Requested appointments**, **Search scheduled appointments**, **Accepted appointments** translated from FR -->

![Bottom of the General searches tab with the alerts and status searches (French interface)](../../.gitbook/assets/fr_gestionnaire-vues-02.png)

*Note: This screenshot shows the French interface and will be replaced with an English capture.*
<!-- SCREENSHOT-TODO: capture in English | fr_gestionnaire-vues-02.png | Bottom of the General searches tab with appointment alerts and status searches -->

![Unavailabilities tab with MySearch 1 to 5 for unavailabilities (French interface)](../../.gitbook/assets/fr_gestionnaire-vues-indisponibilites-01.png)

*Note: This screenshot shows the French interface and will be replaced with an English capture.*
<!-- SCREENSHOT-TODO: capture in English | fr_gestionnaire-vues-indisponibilites-01.png | Unavailabilities tab of the view manager with unavailability MySearch 1 to 5 -->

![Projects tab with the project searches (French interface)](../../.gitbook/assets/fr_gestionnaire-vues-projets-01.png)

*Note: This screenshot shows the French interface and will be replaced with an English capture.*
<!-- SCREENSHOT-TODO: capture in English | fr_gestionnaire-vues-projets-01.png | Projects tab of the view manager with the project searches -->

### Edit a view directly from a results list

On the results page of a MySearch, a status search, or the alerts, the **Edit MySearch** action opens the configuration wizard directly for the displayed view. It is available with permission `1433`. This is the quickest way to adjust an existing view.

### Choose views for the home screen

Each view selected in the **Home page** column appears as a card with a counter on the home screen of the **Planning** module.

1. Select the relevant tab.
2. Select or clear the **Home page** column for each view.
3. Select **Save changes**, at the top right of the page.

![Planning home screen with a user view card and the MySearch counters (French interface)](../../.gitbook/assets/fr_accueil-compteur-01.png)

*Note: This screenshot shows the French interface and will be replaced with an English capture.*
<!-- SCREENSHOT-TODO: capture in English | fr_accueil-compteur-01.png | Planning home screen showing a user view card and the MySearch counter cards -->

### Related pages

* [Configure a view with the wizard](configure-a-view-with-the-wizard.md)
* [Create an administrator view](create-an-administrator-view.md)
* [Create a user view](create-a-user-view.md)
* [Edit, copy, or delete a view](edit-copy-or-delete-a-view.md)

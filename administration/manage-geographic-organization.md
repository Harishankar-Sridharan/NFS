---
description: Manage domains, areas, work sites, sectors and on-call sectors.
---

# Manage geographic organization

Geographic organization structures application data:

* a **domain** groups areas;
* an **Area** is the assignment area for resources, teams and configuration data;
* a **work site** is a shared workplace for several resources, such as an agency, depot or store;
* a **sector** and an **on-call sector** divide activity, for example by city.

## Access the feature

| Entry          | Navigation                                       | List filters        |
| -------------- | ------------------------------------------------ | ------------------- |
| Domain         | `Administration > Company data > Domain`         | —                   |
| Area         | `Administration > Company data > Area`         | Domain              |
| Work site      | `Administration > Company data > Work site`      | Area, Use, Active |
| Sector         | `Administration > Company data > Sector`         | Area, Work site   |
| On-call sector | `Administration > Company data > On-call sector` | Area, Work site   |

## Domain

A domain record contains **Name**\* and two lists:

* **Other areas (Ctrl+ multi-select)**: available areas;
* on the right, the domain's areas.

Select one or more areas. Use **>** and **<** to move the selection, or **>>** and **<<** to move every area. Then select **Save**.

![Domain record](../.gitbook/assets/en_domain.png)

## Area

The list displays each area's **Name**, **Domain** and **Description**. The record contains these tabs:

| Tab             | Content                                                                                                                      |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **Information** | Name\*, Abbreviation, Description, Domain, Time zone and **Address** section                                                 |
| **Contact**     | Contact 1 and Contact 2: Title, First name, Last name, Job title, Mobile phone, Office phone, Business email and Description |
| **Teams**       | Teams assigned to the area                                                                                                 |
| **Departments** | Area departments                                                                                                           |
| **Cities**      | Area cities                                                                                                                |
| **Work sites**  | Area work sites                                                                                                            |
| **Resources**   | Area resources                                                                                                             |

![Area Information tab](../.gitbook/assets/en_region_info.png)

In the **Teams** tab, select **Add** to assign a team. Select a team in the **Delete** column to remove it.

![Area Teams tab](../.gitbook/assets/en_region_teams.png)

## Work site

The list displays **Name**, **Area**, **Work site type** and **Description**. By default, the **Active** filter is set to `Yes`.

![Work sites list](../.gitbook/assets/en_worksites.png)

The record has **Information**, **Contact**, **Resources**, **Sectors**, **On-call sectors**, **Customers**, **Preferences** and **Stock** tabs.

The **Information** tab contains:

* **Name**\*, **Abbreviation**, **Type**\* such as `Standard`, **Description**, **Area**\*, **Parent work site** and **Time zone**;
* the **Address** section, with **Validate address**, **Map** and **Street View** buttons.

![Work site Information tab](../.gitbook/assets/en_worksite_info.png)

The **Resources** tab lists resources assigned to the site, with their **Type**, **Start city**, **Return city** and **Team**. A second list contains **Secondary resources**.

![Work site Resources tab](../.gitbook/assets/en_worksite_resources.png)

The **Customers** tab lists customers assigned to the work site. The **Stock** tab contains **Stock** and **Stock2** fields.

**Deactivate**, **Delete** and **Duplicate** are available on a work-site record.

## Sector

1. Select **Create a sector**.
2. Enter the **Name** and **Area**.
3. Optionally complete **Abbreviation**, **Color**, **Parent work site**, **Resource type**, **Week template** and **Description**.
4. Select **Save**.

![Sector creation form with the Information tab (French interface)](../.gitbook/assets/fr_secteur-creer-01.png)

*Note: This screenshot shows the French interface and will be replaced with an English capture.*
<!-- SCREENSHOT-TODO: capture in English | fr_secteur-creer-01.png | New sector form, Information tab -->

After saving, the record displays **Information**, **Contact**, **Preferences**, **Address**, **Cities**, **Resources** and **Customers** tabs.

In the **Cities** tab, enter **City**, **Government code**, **Postcode** and **Country**. Select **Validate address**, then **Add**. The **cities belong only to this sector** checkbox appears beneath the list.

![Cities tab of a sector (French interface)](../.gitbook/assets/fr_secteur-villes-01.png)

*Note: This screenshot shows the French interface and will be replaced with an English capture.*
<!-- SCREENSHOT-TODO: capture in English | fr_secteur-villes-01.png | Sector record, Cities tab -->

## On-call sector

An on-call sector record has **Information**, **Contact**, **Address**, **Cities** and **Customers** tabs. The **Information** tab contains **Name**\*, **Abbreviation**, **Color**, **Area**\*, **Work site** and **Description**.

## Things to note

* Use **Validate address** to check addresses before saving.
* To manage teams, see [Manage teams](manage-teams.md).

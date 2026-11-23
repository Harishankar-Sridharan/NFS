---
description: Circulation example that imports customers, unavailabilities, and appointments dropped as CSV files every evening, then runs a batch optimization.
---

# Import customer data every evening, then optimize

The customer's information system (IS) drops three CSV files every day: customers, field worker unavailabilities, and appointments. At 9:30 pm, Nomadia Field Service imports them in that order, produces a report, then runs the batch optimization named `MyOptim` on the up-to-date data.

## Before you start

* The files follow the format described in `Administration > CSV Files > CSV Import/Export Template`.
* The name of each file contains `customer`, `Unavailability`, and `appointment` respectively.
* An optimization named `MyOptim` exists in Nomadia Field Service.

![Example of a nightly CSV import followed by an optimization: time trigger, import directory, external listener, batch grouping, CSV import, and batch optimization](../.gitbook/assets/en_circulation_example_nightly_import.png)

## Configuration

```
<?xml version="1.0" encoding="UTF-8"?>

<circulation-config>

  <circulation-block>

    <description>Import nocturne des clients, indisponibilités et interventions, puis optimisation</description>

    <listeners>

      <outside-listeners>

        <outside-listener>

          <id>import-csv-ecouteur</id>

          <input-medium>import-csv-repertoire</input-medium>

          <router>import-csv-lot</router>

        </outside-listener>

      </outside-listeners>

    </listeners>

    <routers>

      <filter-routers>

        <superset-pinning-filter-router>

          <id>import-csv-lot</id>

          <router>import-csv-traitement</router>

          <nextRouter>optimisation-nuit</nextRouter>

        </superset-pinning-filter-router>

      </filter-routers>

      <processor-routers>

        <inside-processors>

          <exchange-records-csv-processor separator=";" textDelimiter='"' valueListSeparator="," dateFormat="dd/MM/yyyy">

            <id>import-csv-traitement</id>

            <alert-application-log-enabled>true</alert-application-log-enabled>

            <geocoding-tolerance-type>7</geocoding-tolerance-type>

            <geocoding-min-score>0.85</geocoding-min-score>

            <ungeocoded-default-worksite>1</ungeocoded-default-worksite>

            <report-router>import-csv-rapport</report-router>

            <error-router>import-csv-erreurs</error-router>

          </exchange-records-csv-processor>

          <batch-optim-processor>

            <id>optimisation-nuit</id>

            <optim-name>MyOptim</optim-name>

          </batch-optim-processor>

        </inside-processors>

        <outside-processors>

          <simple-medium-sender>

            <id>import-csv-rapport</id>

            <output-medium>import-csv-sortie-rapport</output-medium>

            <marshaller>pseudoMarshaller</marshaller>

          </simple-medium-sender>

          <simple-medium-sender>

            <id>import-csv-erreurs</id>

            <output-medium>import-csv-sortie-erreurs</output-medium>

            <marshaller>pseudoMarshaller</marshaller>

          </simple-medium-sender>

        </outside-processors>

      </processor-routers>

    </routers>

    <mediums>

      <input-mediums>

        <directory-input-medium>

          <id>import-csv-repertoire</id>

          <location>D:\ECHANGES\A_IMPORTER</location>

          <message-selector>filesList</message-selector>

          <delete-on-success>true</delete-on-success>

          <failure-trash-location>D:\ECHANGES\REJETS</failure-trash-location>

          <trigger-files-list>customer|Unavailability|appointment</trigger-files-list>

          <instant-trigger>declencheur-21h30</instant-trigger>

        </directory-input-medium>

      </input-mediums>

      <output-mediums>

        <directory-output-medium>

          <id>import-csv-sortie-rapport</id>

          <location>D:\ECHANGES\JOURNAUX\SUCCES</location>

          <filename-pattern>rapport-{0}-{3}-{6}.csv</filename-pattern>

        </directory-output-medium>

        <directory-output-medium>

          <id>import-csv-sortie-erreurs</id>

          <location>D:\ECHANGES\JOURNAUX\ERREURS</location>

          <filename-pattern>erreurs-{0}-{3}-{6}.csv</filename-pattern>

        </directory-output-medium>

      </output-mediums>

    </mediums>

    <transformers>

      <marshallers>

        <by-class-appt-marshaller>

          <id>pseudoMarshaller</id>

          <classname>com.geoconcept.schedule.logic.circulation.impl.PseudoMarshaller</classname>

        </by-class-appt-marshaller>

      </marshallers>

    </transformers>

    <triggers>

      <instant-trigger cron-periodicity="0 30 21 ? * *">

        <id>declencheur-21h30</id>

      </instant-trigger>

    </triggers>

  </circulation-block>

</circulation-config>
```

## Reading the example

* The trigger `declencheur-21h30` (cron expression `0 30 21 ? * *`) starts the directory scan every evening at 9:30 pm.
* In `filesList` mode, the batch is processed only when the three expected files (`trigger-files-list`) are present. They are passed on in the order of the list.
* The `superset-pinning-filter-router` router passes each file to the import, then, after the last file of the batch, calls the optimization (`nextRouter`).
* The import geocodes addresses (minimum score 0.85). Reports and errors are written to two separate directories.
* Files processed successfully are deleted (`delete-on-success`). Files that fail are moved to `D:\ECHANGES\REJETS`.

## Result

Every evening, customers, unavailabilities, and appointments are created or updated, a report is available in `D:\ECHANGES\JOURNAUX\SUCCES`, and the `MyOptim` optimization starts at the end of the import.

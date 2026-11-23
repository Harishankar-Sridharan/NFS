---
description: Circulation example that exports as CSV each appointment that becomes Confirmed or stops being Confirmed.
---

# Export the appointments that become Confirmed

Each time an appointment becomes Confirmed or leaves that status, Nomadia Field Service writes a CSV file to a directory read by the customer's ERP.

![Export of confirmed appointments: appointment, appointment listener, CSV export, and output directory, with the status transition filter](../.gitbook/assets/en_circulation_example_confirmed_export.png)

## Configuration

```
<?xml version="1.0" encoding="UTF-8"?>

<circulation-config>

  <circulation-block>

    <description>Export CSV de chaque intervention qui passe au statut Confirmé ou qui le quitte</description>

    <listeners>

      <inside-listeners>

        <appointment-listener>

          <id>interventions-confirmees</id>

          <router>export-intervention</router>

          <status-transition-filter>*:*:0,*:31:1,31:*:1</status-transition-filter>

        </appointment-listener>

      </inside-listeners>

    </listeners>

    <routers>

      <processor-routers>

        <outside-processors>

          <csv-record-export-processor separator=";" dateFormat="dd/MM/yyyy" timeFormat="HH:mm">

            <id>export-intervention</id>

            <output-medium>export-repertoire</output-medium>

            <marshaller>pseudoMarshaller</marshaller>

            <listField>APPOINTMENTID,CUSTOMERID,TASKTYPES,ASSIGNEDRESSOURCES,DATEAPPOINTMENT,TIMEAPPOINTMENT,STATUS,ADDRESS,CITY,CODEZONE,DURATION</listField>

          </csv-record-export-processor>

        </outside-processors>

      </processor-routers>

    </routers>

    <mediums>

      <output-mediums>

        <directory-output-medium>

          <id>export-repertoire</id>

          <location>D:\ECHANGES\EXPORT</location>

          <filename-pattern>intervention-{0}.csv</filename-pattern>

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

  </circulation-block>

</circulation-config>
```

## Reading the example

* The filter `*:*:0,*:31:1,31:*:1` first rejects all changes, then allows those that lead to status 31 (Confirmed) and those that leave it (see Status transition filter<!-- TODO-LINK: module-circulation/reference/ecouteurs -->).
* `listField` lists the exchange model fields that are exported, in the order of the file columns.
* The file name is built with the creation date and time (`{0}`); see Output media<!-- TODO-LINK: module-circulation/reference/mediums -->.

## Result

Confirming an appointment in the schedule produces an `intervention-<date>.csv` file in `D:\ECHANGES\EXPORT`. Moving an appointment that remains Planned produces no file.

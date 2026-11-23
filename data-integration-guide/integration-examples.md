---
description: "Complete fictitious data set: CSV files, updates, deletion, and web service calls."
---

# Integration examples

The following examples form a single fictitious data set: the maintenance company "Démo Services" integrates a region, an agency, a team, an intervention type, two technicians, a customer, and an appointment. The files use the default parameters of the import from the interface: separator `;`, list separator `,`, dates dd/MM/yyyy.

## 1. Organization

01\_Area.csv

```
AREAID;AREANAME;DESCRIPTION
REG_IDF;Île-de-France;Région de démonstration
```

02\_Worksite.csv

```
WORKSITEID;WORKSITENAME;AREAID;ADDRESS;CODEZONE;CITY;COUNTRY;XGEO;YGEO
AG_PARIS_N;Agence Paris Nord;REG_IDF;10 rue de l'Exemple;75018;Paris;France;2.3522;48.8925
```

03\_Team.csv

```
TEAMID;TEAMNAME;AREAID;ACTIVE
EQ_NORD;Équipe Nord;REG_IDF;1
```

## 2. Activity reference data

04\_Qualification.csv

```
QUALIFICATIONID;QUALIFICATIONNAME;AREAID
QUAL_GAZ;Habilitation gaz;REG_IDF
```

05\_TaskTypeGroup.csv

```
TASKTYPEGROUPID;TASKTYPEGROUPNAME;AREAID
TTG_MAINT;Maintenance;REG_IDF
```

06\_TaskType.csv

```
TASKTYPEID;TASKTYPENAME;TASKTYPEGROUPID;DURATION;QUALIFICATIONS
TT_ENTRETIEN;Entretien annuel chaudière;TTG_MAINT;60;QUAL_GAZ
TT_DEPANNAGE;Dépannage;TTG_MAINT;90;
```

07\_UnavailabilityType.csv

```
UNAVAILABILITYTYPEID;UNAVAILABILITYTYPENAME;ISWORKTIME
IND_FORM;Formation;1
```

## 3. Resources

08\_HumanResource.csv

```
RESOURCEID;RESOURCELASTNAME;RESOURCEFIRSTNAME;AREAID;WORKSITEID;TEAMID;OPTIMIZABLE;QUALIFICATIONS;ADDRESS;CODEZONE;CITY;XGEO;YGEO
TECH_001;MARTIN;Julie;REG_IDF;AG_PARIS_N;EQ_NORD;1;QUAL_GAZ;1 place de l'Exemple;93200;Saint-Denis;2.3580;48.9362
TECH_002;DURAND;Karim;REG_IDF;AG_PARIS_N;EQ_NORD;1;;5 avenue de la Démo;92110;Clichy;2.3060;48.9042
```

09\_TaskPriorities.csv

```
PRIORITY_RESOURCEID;PRIORITY_TASK_TYPEID;PRIORITYMANUALOPTIM;PRIORITYREALTIMEOPTIM;PRIORITYBATCHOPTIM
TECH_001;TT_ENTRETIEN;1;100;100
TECH_002;TT_DEPANNAGE;1;100;100
```

10\_Unavailability.csv

```
UNAVAILABILITYID;RESOURCEID;UNAVAILABILITY_TYPEID;DATEBEGIN;TIMEBEGIN;DATEEND;TIMEEND
IND_0001;TECH_001;IND_FORM;16/11/2026;08:00;16/11/2026;12:00
```

## 4. Customers

11\_Customer.csv

```
CUSTOMERID;CUSTOMERNAME;AREAID;WORKSITEID;ADDRESS;CODEZONE;CITY;XGEO;YGEO
CLI_1001;Boulangerie des Lilas;REG_IDF;AG_PARIS_N;12 rue des Lilas;75019;Paris;2.3912;48.8786
```

12\_Contact.csv

```
CONTACTID;CUSTOMERID;CONTACTLASTNAME;CONTACTFIRSTNAME;ISMAIN;CONTACTCELLULARPHONE;CONTACTWORKEMAIL
CT_1001;CLI_1001;BERNARD;Claire;1;0600000000;contact@exemple.invalid
```

## 5. Appointments

13\_Appointment.csv – creation of an appointment to schedule, with slot search

```
APPOINTMENTID;CUSTOMERID;TASKTYPES;DURATION;DATEMINBEGIN;DATEMAXEND;STATUS;ACTION
ITV_5001;CLI_1001;TT_ENTRETIEN;60;16/11/2026;27/11/2026;21;SCHEDULE
```

The appointment is created with the Requested status (21), then Nomadia Field Service looks for a slot (SCHEDULE). Only Julie MARTIN has the skill QUAL\_GAZ required by the type TT\_ENTRETIEN; she is unavailable on the morning of 16/11/2026 (dd/MM/yyyy).

## 6. Updates

Extension of the completion period (update-only mode)

```
APPOINTMENT$ID;DATEMAXEND
ITV_5001;04/12/2026
```

Completion declaration

```
APPOINTMENTID;CUSTOMERID;STATUS;ACHIEVEMENT_STARTDATETIME;ACHIEVEMENT_ENDDATETIME;ACHIEVEMENT_RESOURCES
ITV_5001;CLI_1001;3;18/11/2026 09:00;18/11/2026 10:05;TECH_001
```

A "Completed" (3) declaration on an appointment that was never scheduled is converted to Unplanned (35); it is refused if no completion date is provided.
<!-- REVIEW: The status labels "Réalisé" and "Imprévu" are translated as "Completed" (3) and "Unplanned" (35), as in the appointment lifecycle diagram. -->

## 7. Deletion and deactivation

Deleting an appointment

```
APPOINTMENTID;CUSTOMERID;ACTION
ITV_5001;CLI_1001;DELETE
```

Deactivating a customer

```
CUSTOMER$ID;ACTIVE
CLI_1001;0
```

## 8. Calling the setEntities web service (REST, JSON)

Request

```
POST /rest/entities/json/setEntities
Content-Type: application/json
{
  "commonInfo": { "version": "1", "key": "<clé API>", "language": "fr",
    "userLogin": "integration.demo", "userPassword": "<mot de passe>" },
  "dateFormat": "dd/MM/yyyy",
  "separatorInListOfValues": ",",
  "geocodingOptions": { "geocodingType": "AT_STREET_NUMBER", "minScore": 0.8, "defaultWorkSiteId": "" },
  "useSingleTransaction": false,
  "entities": [
    { "APPOINTMENTID": "ITV_5002", "CUSTOMERID": "CLI_1001", "TASKTYPES": "TT_DEPANNAGE",
      "DATEMINBEGIN": "19/11/2026", "DATEMAXEND": "20/11/2026", "STATUS": "21", "ACTION": "SCHEDULE" }
  ]
}
```

Response (structure taken from the online help examples)

```
{
  "sessionId": "<identifiant de session>",
  "result": { "success": true, "detail": "One or more entities successfully imported" },
  "nbSuccess": "1",
  "nbFailure": "0",
  "errors": []
}
```

## 9. Export through a web service (GetEntitiesProperties)

Export of the appointments modified since yesterday (request)

```
POST /rest/exportEntities/json/getEntitiesProperties
Content-Type: application/json
{
  "sessionId": "<identifiant de session>",
  "entityName": "Appointment",
  "fieldNames": "APPOINTMENTID,CUSTOMERID,STATUS,DATEAPPOINTMENT,ASSIGNEDRESOURCES",
  "dateFormat": "dd/MM/yyyy",
  "extractionKind": "LASTUPDATED",
  "extractionParam": "1"
}
```

## 10. Error example

Authentication refused (WRONG\_LOGIN\_PASSWORD)

```
{
  "sessionId": "",
  "result": { "success": false, "errorCode": 20, "detail": "<message>" }
}
```

Previous: [Logging and supervision](logging-and-supervision.md)

Next: [Best practices](best-practices.md)

---
description: "Exchange model reference: entities and fields of the Exports only domain."
---

# Exports only

## Agenda event (AgendaEvent)

Agenda event. This export-only table describes the slots in the resource schedules for a given period.

**Identifier:** AGENDAEVENTID · **Required:** AGENDAEVENTID · Export only

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| AGENDAEVENTID | ID | Yes | E |  | Agenda event identifier | 201204170000000004801RID · default: ID built by Nomadia Field Service by compacting the date,… |
| AGENDAEVENTKIND | String |  | E |  | Agenda event category | APPOINTMENT\_SLOT, UNAVAILABILITY\_SLOT, REST\_MORNING, REST\_EVENING, REST\_UNWOR… |
| AGENDARESOURCEID | Ref. |  | E | Human resource | Resource identifier |  |
| STARTDATE | Date |  | E |  | Date of the event start day | 01/01/2012 |
| ENDDATE | Date |  | E |  | Date of the event end day | 01/01/2012 |
| STARTDATETIME | Date-time |  | E |  | Date/time of the event start day | 01/01/2012 08:00 |
| ENDDATETIME | Date-time |  | E |  | Date/time of the event end day | 01/01/2012 18:00 |
| STARTTIME | Time |  | E |  | Event start time | 08:00 or 480 |
| ENDTIME | Time |  | E |  | Event end time | 18:00 or 1280 |
| ACTIVITYSTARTDATE | Date |  | E |  | Date of the activity start day | 01/01/2012 |
| ACTIVITYENDDATE | Date |  | E |  | Date of the activity end day | 01/01/2012 |
| ACTIVITYSTARTDATETIME | Date-time |  | E |  | Date/time of the activity start day | 01/01/2012 08:00 |
| ACTIVITYENDDATETIME | Date-time |  | E |  | Date/time of the activity end day | 01/01/2012 18:00 |
| ACTIVITYSTARTTIME | Time |  | E |  | Activity start time | 08:00 or 480 |
| ACTIVITYENDTIME | Time |  | E |  | Activity end time | 18:00 or 1280 |
| EVENTAPPOINTMENTID | Ref. |  | E | Appointment | Appointment identifier for appointment events |  |
| EVENTAPPOINTMENTCUSTOMERID | Ref. |  | E | Appointment | Identifier of the appointment's customer for appointment events |  |
| EVENTAPPOINTMENTTASKTYPES (synonym: EVENTAPPOINTMENTTASKTYPEIDS) | Ref. list |  | E | Intervention type | Identifiers of the appointment's task types |  |
| EVENTAPPOINTMENTSTATUS | Integer |  | E |  | Appointment status | 2 (scheduled) - 30 (booked) - 31 (confirmed) - 3 (completed) |
| EVENTUNAVAILABILITYID | Ref. |  | E | Unavailability | Unavailability identifier |  |
| EVENTUNAVAILABILITYKINDID | Ref. |  | E | Unavailability type | Unavailability type identifier |  |
| EVENTEXCEPTLOCATIONID | Ref. |  | E | Exceptional location | Exceptional location identifier |  |
| EVENTEXCEPTLOCATIONSTATUS | Integer |  | E |  | Exceptional location status | 2 (confirmed) - 1 (unconfirmed) |
| ADDRESS | Address |  | E |  | Postal address of the event or activity (street + street number) | 66 avenue du Maine |
| CITY | Address |  | E |  | City of the event or activity address | PARIS |
| CODEZONE | Address |  | E |  | Postcode of the event or activity | 75014 |
| ADDRESSINFO | Address |  | E |  | Additional address information for the event or activity | 3ème étage, porte droite |
| COUNTRY | Address |  | E |  | ISO country code | FR, UK, DE, SP, CH etc |
| X | Coord. X |  | E |  | X coordinate of the event or activity (from geocoding and projected on a map) | 258470.17 |
| Y | Coord. Y |  | E |  | Y coordinate of the event or activity (from geocoding and projected on a map) | 6247669.8 |
| XGEO | Longitude |  | E |  | Geographic longitude of the event or activity (GPS position) | 2.32168 |
| YGEO | Latitude |  | E |  | Geographic latitude of the event or activity (GPS position) | 48.83928 |
| XYNMEA | Coord. NMEA |  | E |  | Geographic long/lat position of the event or activity (NMEA sentence used by some GPS devices) |  |
| GEOCODING\_TYPE | Geocoding |  | E |  | Address geocoding type (1: to the municipality, 2: to the street, 3: to the approximate street number, 4: to the exact street number, 5: geopositioned) | 4 |
| GEOCODING\_SCORE | Geocoding |  | E |  | Address geocoding score between 0.0 and 1.0 | 0.855 |
| EVENTDESCRIPTION | Text |  | E |  | Description of the event or of the associated activity |  |
| EVENTDURATION | Duration |  | E |  | Event duration |  |
| ACTIVITYDURATION | Duration |  | E |  | Total duration of the activity made up of this event (appointment or unavailability) |  |
| AGENDAACTIVITYID | ID |  | E |  | Activity identifier of the agenda events | App01 · default: Depending on the case: reference of the appointment, of the unavailab… |
| BUILDING | Address |  | E |  | Building name | Bat. A |
| INITIALINPUT | Address |  | E |  | Initial address (address + postcode + city) | 66 avenue du Maine 75014 PARIS |
| DISTRICT | Address |  | E |  | Département |  |
| EVENTABBREVIATION | String |  | E |  | Abbreviation of the entity associated with the event |  |
| EVENTENTITYTYPEID | Ref. |  | E |  | ID of the type of entity associated with the event, available for on-call duties (on-call duty type), expertise periods (expertise type), and unavailabilities (unavailability type) |  |
| EVENTENTITYTYPENAME | String |  | E |  | Name of the type of entity associated with the event, available for on-call duties (on-call duty type), expertise periods (expertise type), and unavailabilities (unavailability type) |  |
| EVENTENTITYTYPEABBREVIATION | String |  | E |  | Abbreviation of the type of entity associated with the event, available for on-call duties (on-call duty type), expertise periods (expertise type), and unavailabilities (unavailability type) |  |
| DUTYID | Ref. |  | E | Duty | ID of the on-call duty associated with the event. Warning: on-call duty events are generally filtered; use SELECTEDEVENTS:DUTY to export them |  |
| DUTYTYPEID | Ref. |  | E | Duty type | ID of the on-call duty type associated with the event. Warning: on-call duty events are generally filtered; use SELECTEDEVENTS:DUTY to export them |  |
| JOBPERIODID | Ref. |  | E | Resource job profile | ID of the profile or expertise period associated with the event. Warning: expertise periods are generally filtered in the agenda; use SELECTEDEVENTS:JOBPERIOD to export them. |  |
| JOBPERIODTYPEID | Ref. |  | E | Resource type | ID of the type of profile or expertise period associated with the event. Warning: expertise periods are generally filtered in the agenda; use SELECTEDEVENTS:JOBPERIOD to export them. |  |
| WORKDAYTYPEID | Ref. |  | E | Day template | ID of the day template associated with the rest event, if it does not come from the field worker's standard week |  |
| WORKWEEKTYPEID | Ref. |  | E | Week template | ID of the week template applied to the day associated with the rest event, if it does not come from the field worker's standard week |  |
| MOVEDISTANCEINMETER | Integer |  | E |  | Travel distance (in meters) |  |
| MOVETIMEINMINUTE | Integer |  | E |  | Travel time (in minutes) |  |
| DESTINATION\_ADDRESS | Address |  | E |  | *Description not provided in the model.* | 66 avenue du Maine |
| DESTINATION\_CITY | Address |  | E |  | *Description not provided in the model.* | PARIS |
| DESTINATION\_CODEZONE | Address |  | E |  | *Description not provided in the model.* | 75014 |
| DESTINATION\_ADDRESSINFO | Address |  | E |  | *Description not provided in the model.* | 3rd floor, right door |
| DESTINATION\_COUNTRY | Address |  | E |  | *Description not provided in the model.* | FR, UK, DE, SP, CH etc. |
| DESTINATION\_X | Coord. X |  | E |  | *Description not provided in the model.* | 258470.17 |
| DESTINATION\_Y | Coord. Y |  | E |  | *Description not provided in the model.* | 6247669.8 |
| DESTINATION\_XGEO | Longitude |  | E |  | *Description not provided in the model.* | 2.32168 |
| DESTINATION\_YGEO | Latitude |  | E |  | *Description not provided in the model.* | 48.83928 |
| DESTINATION\_XYNMEA | Coord. NMEA |  | E |  | *Description not provided in the model.* |  |
| DESTINATION\_GEOCODING\_TYPE | Geocoding |  | E |  | *Description not provided in the model.* | 4 |
| DESTINATION\_GEOCODING\_SCORE | Geocoding |  | E |  | *Description not provided in the model.* | 0,855 |
| DESTINATION\_BUILDING | Address |  | E |  | *Description not provided in the model.* | BLOCK A |
| DESTINATION\_INITIALINPUT | Address |  | E |  | *Description not provided in the model.* | 66 avenue du Maine 75014 PARIS |
| DESTINATION\_DISTRICT | Address |  | E |  | *Description not provided in the model.* |  |

<!-- REVIEW: several example/default values are truncated in the source (AGENDAEVENTID, AGENDAEVENTKIND, AGENDAACTIVITYID); kept as is. -->

## Application event (ApplicationEvent)

Application events. This export-only table contains the event log for a given period.

**Identifier:** — · **Required:** APPLICATIONEVENTID · Export only

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| APPLICATIONEVENTID | String | Yes | E |  | Application event identifier |  |
| APPLICATIONEVENTCREATEDATETIME | Date-time |  | E |  | Event creation date and time | 2014/07/14 11:00 |
| APPLICATIONEVENTKIND | Integer |  | E |  | Event type, integer code among the following entities; creation:100, update:150, deactivation:200; import warning:300, error:330, summary:360; export warning:400, error:430, summary:460; communication warning:500, error 550; process start:600, end:650; service call:700, completed:730, failed:760; parameter updated:800, optimization updated:810; batch optimization warning:900, error:910, summary:950 | 910 |
| APPLICATIONEVENTLEVEL | String |  | E |  | Event level string, gives the event level among DEBUG,INFO,ALERT,WARN,ERROR,SEVERE,FATAL | ERROR |
| APPLICATIONEVENTMESSAGE | String |  | E |  | Message: short description of the cause of the alert |  |
| APPLICATIONEVENTCODE | Integer |  | E |  | Event code: integer, code specific to the alert. | 1 |
| APPLICATIONEVENTENTITYID | String |  | E |  | Identifier of the entity involved in the alert, if applicable | APPT\_001 |
| APPLICATIONEVENTENTITYKEY | String |  | E |  | Internal identifier of the entity involved in the alert | 41235 |
| APPLICATIONEVENTENTITYCLASSNAME | String |  | E |  | Event class name: string indicating the class of the entity involved in the alert (appointment, unavailability) or the class of the calling process |  |
| APPLICATIONEVENTSOURCE | String |  | E |  | Source name: describes the source of the event |  |
| APPLICATIONEVENTAREAID | String |  | E |  | Region identifier, if applicable |  |
| APPLICATIONEVENTOPERATORLOGIN | String |  | E |  | *Description not provided in the model.* |  |
| APPLICATIONEVENTDURATIONMILLIS | Integer |  | E |  | *Description not provided in the model.* |  |

## Agenda day summary (AgendaDaySummary)

Exportable record that summarizes a person's activity over one day.

**Identifier:** SUMMARYAGENDADAYID · **Required:** SUMMARYAGENDADAYID · Export only

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| SUMMARYAGENDADAYID | ID | Yes | E |  | Identifier of a field worker day summary agenda |  |
| SUMMARYAGENDARESOURCEID | Ref. |  | E | Human resource | Field worker identifier |  |
| SUMMMARYAGENDADATE | Date |  | E |  | Date of the summarized day | 2013/01/01 |
| MOVESCOUNT | Integer |  | E |  | Number of trips |  |
| TRAVELTIME | Duration |  | E |  | Total travel time for the day, in minutes |  |
| TRAVELDISTANCE | Real |  | E |  | Total travel distance for the day, in meters |  |
| APPOINTMENTSCOUNT | Integer |  | E |  | Number of appointments scheduled for the day |  |
| APPOINTMENTSDURATION | Duration |  | E |  | Total duration of the day's appointments, in minutes |  |
| DAYDURATION | Duration |  | E |  | Total time actually open for work in the day, in minutes (time between the observed start of the workday and the observed end of the workday, including the lunch break and excluding unworked unavailabilities) |  |
| BREAKDURATION | Duration |  | E |  | Lunch break duration |  |
| UNAVAILABILITIESCOUNT | Integer |  | E |  | Number of unavailabilities during the day |  |
| UNAVAILABILITIESDURATION | Duration |  | E |  | Total duration of the day's unavailabilities, in minutes |  |
| HASEXCEPTLOCATIONMORNING | Boolean |  | E |  | Boolean, true if the morning involves an overnight stay |  |
| HASEXCEPTLOCATIONEVENING | Boolean |  | E |  | Boolean, true if the evening involves an overnight stay |  |
| AVAILABLEDURATION | Duration |  | E |  | Duration of the working time minus the duration of the activities |  |
| UNWORKDURATION | Duration |  | E |  | Duration of the waiting times between work periods |  |
| WORKUNAVAILABILITIES | Integer |  | E |  | Number of worked unavailabilities |  |
| WORKUNAVAILABILITIESDURATION | Duration |  | E |  | Worked unavailability duration |  |
| UNWORKUNAVAILABILITIES | Integer |  | E |  | Number of unworked unavailabilities |  |
| UNWORKUNAVAILABILITIESDURATION | Duration |  | E |  | Unworked unavailability duration |  |
| FIRSTTRAVELTIME | Duration |  | E |  | Duration of the first trip to the first visit |  |
| LASTTRAVELTIME | Duration |  | E |  | Duration of the last trip back from the last visit |  |
| RATETRAVELKMBYVISIT | Real |  | E |  | Average number of kilometers per visit |  |
| TRAVELTIMEONVISITTIME | Real |  | E |  | Ratio of travel time to visit time |  |
| RATEVISITTIMEONWORKTIME | Real |  | E |  | Ratio of visit time to work time |  |
| RATEWORKEDTIMEONWORKTIME | Real |  | E |  | Ratio of time actually worked to work time |  |
| FIRSTTRAVELONRESTTIME | Duration |  | E |  | Duration of the first trip outside working hours |  |
| LASTTRAVELONRESTTIME | Duration |  | E |  | Duration of the last trip outside working hours |  |
| ISRESOURCEACTIVE | Boolean |  | E |  | Flag set to true if the resource is active on that day |  |
| DAYREGULARDURATION | Duration |  | E |  | Total time declared at work in the day, in minutes (time between the start of the workday and the end of the workday, excluding the lunch break) |  |
| DAYREGULARAMPLITUD | Duration |  | E |  | Total span of the workday, in minutes (time between the start of the workday and the end of the workday, including the lunch break) |  |
| FIRSTTRAVELDISTANCE | Real |  | E |  | Distance of the first trip to the first visit, in meters |  |
| LASTTRAVELDISTANCE | Real |  | E |  | Distance of the last trip back from the last visit, in meters |  |

## Agenda week summary (AgendaWeekSummary)

Exportable record that summarizes a person's activity over one day.

**Identifier:** SUMMARYAGENDAWEEKID · **Required:** SUMMARYAGENDAWEEKID · Export only

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| SUMMARYAGENDAWEEKID | ID | Yes | E |  | Identifier of a field worker day summary agenda |  |
| SUMMARYAGENDARESOURCEID | Ref. |  | E | Human resource | Field worker identifier |  |
| SUMMMARYAGENDAWEEK | Date |  | E |  | Date of the summarized day | default: 2013/01/01 |
| MOVESCOUNT | Integer |  | E |  | Number of trips |  |
| TRAVELTIME | Duration |  | E |  | Total travel time for the day, in minutes |  |
| TRAVELDISTANCE | Real |  | E |  | Total travel distance for the day, in meters |  |
| APPOINTMENTSCOUNT | Integer |  | E |  | Number of appointments scheduled for the day |  |
| APPOINTMENTSDURATION | Duration |  | E |  | Total duration of the day's appointments, in minutes |  |
| WEEKDURATION | Duration |  | E |  | Total possible working time for the week in minutes (time between the start and end of work hours, excluding the lunch break and unworked unavailabilities) |  |
| BREAKDURATION | Duration |  | E |  | Lunch break duration |  |
| UNAVAILABILITIESCOUNT | Integer |  | E |  | Number of unavailabilities during the day |  |
| UNAVAILABILITIESDURATION | Duration |  | E |  | Total duration of the day's unavailabilities, in minutes |  |
| HASEXCEPTLOCATIONMORNING | Boolean |  | E |  | Boolean, true if the morning involves an overnight stay |  |
| HASEXCEPTLOCATIONEVENING | Boolean |  | E |  | Boolean, true if the evening involves an overnight stay |  |
| AVAILABLEDURATION | Duration |  | E |  | Duration of the available time |  |
| UNWORKDURATION | Duration |  | E |  | Working time (visit duration + worked unavailability duration + worked travel duration) |  |
| WORKUNAVAILABILITIES | Integer |  | E |  | Number of worked unavailabilities |  |
| WORKUNAVAILABILITIESDURATION | Duration |  | E |  | Worked unavailability duration |  |
| UNWORKUNAVAILABILITIES | Integer |  | E |  | Number of unworked unavailabilities |  |
| UNWORKUNAVAILABILITIESDURATION | Duration |  | E |  | Unworked unavailability duration |  |
| FIRSTTRAVELTIME | Duration |  | E |  | Duration of the first trip to the first visit |  |
| LASTTRAVELTIME | Duration |  | E |  | Duration of the last trip back from the last visit |  |
| RATETRAVELKMBYVISIT | Real |  | E |  | Average number of kilometers per visit |  |
| TRAVELTIMEONVISITTIME | Real |  | E |  | Ratio of travel time to visit time |  |
| RATEVISITTIMEONWORKTIME | Real |  | E |  | Ratio of visit time to work time |  |
| RATEWORKEDTIMEONWORKTIME | Real |  | E |  | Ratio of time actually worked to work time |  |
| FIRSTTRAVELONRESTTIME | Duration |  | E |  | Duration of the first trip outside working hours |  |
| LASTTRAVELONRESTTIME | Duration |  | E |  | Duration of the last trip outside working hours |  |
| ISRESOURCEACTIVE | Boolean |  | E |  | Flag set to true if the resource is active on any day of that week |  |
| WEEKREGULARDURATION | Duration |  | E |  | Total possible working time for the day, in minutes (time between the start and end of work hours, excluding the lunch break) |  |
| WEEKREGULARAMPLITUD | Duration |  | E |  | Usual week span |  |
| FIRSTTRAVELDISTANCE | Real |  | E |  | Distance of the first trip to the first visit, in meters |  |
| LASTTRAVELDISTANCE | Real |  | E |  | Distance of the last trip back from the last visit, in meters |  |

<!-- REVIEW: the AgendaWeekSummary description in the source says "over one day", and several week fields still describe "the day" (e.g. SUMMMARYAGENDAWEEK, WEEKREGULARDURATION); kept as in the source. -->

## Log (Journal)

Definition of the log.

**Identifier:** — · **Required:** AUTHORID, ACTIONDATE, ACTIONTIME · Export only

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| AUTHORID | Ref. | Yes | E | Human resource | User identifier |  |
| ACTIONDATE | Date | Yes | E |  | Action date |  |
| ACTIONTIME | Time | Yes | E |  | Action time |  |
| ACTIONNEWSTATE | Integer |  | E |  | Current status |  |
| ACTIONOLDSTATE | Integer |  | E |  | Previous status |  |
| OBJECTNAME | String |  | E |  | Object name |  |
| NEWOBJECTID | Integer |  | E |  | New object |  |
| OLDOBJECTID | Integer |  | E |  | Previous object |  |
| DESCRIPTION | String |  | E |  | Log description |  |
| OLDAPPOINTMENTID | Ref. |  | E | Appointment | Previous appointment identifier | APP001 |
| NEWAPPOINTMENTID | Ref. |  | E | Appointment | New appointment identifier | APP0057 |
| NEWUNAVAILABILITYID | Ref. |  | E | Unavailability | New appointment identifier | CUST0057 |
| NEWCUSTOMERID | Ref. |  | E | Customer | New appointment identifier | APP0057 |

<!-- REVIEW: in the source, the descriptions of NEWUNAVAILABILITYID and NEWCUSTOMERID say "new appointment identifier" (probable copy-paste); kept as in the source. -->

## Report result (ReportResult)

Definition of report result.

**Identifier:** — · **Required:** REPORTRESULTID · Export only

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| REPORTRESULTID | String | Yes | E |  | *Description not provided in the model.* | REP01 |
| STATUS | String |  | E |  | *Description not provided in the model.* | UNKNOWN/PUBLISHED/SENT/SIGNED/ARCHIVED |
| TEMPLATENAME | String |  | E |  | *Description not provided in the model.* | REPTemplate01 |
| CLASS | String |  | E |  | *Description not provided in the model.* |  |
| RESULTSCRIPT | String |  | E |  | *Description not provided in the model.* |  |
| PATH | String |  | E |  | *Description not provided in the model.* |  |
| LANGUAGE | String |  | E |  | *Description not provided in the model.* |  |
| GENERATIONDATETIME | Date-time |  | E |  | *Description not provided in the model.* |  |
| PUBLICATIONDATETIME | Date-time |  | E |  | *Description not provided in the model.* |  |
| SCORE | Real |  | E |  | *Description not provided in the model.* |  |
| CUSTOMER | Ref. |  | E | Customer | *Description not provided in the model.* | CUST01 |
| APPOINTMENTS | Ref. list |  | E | Appointment | *Description not provided in the model.* | APPT1 |
| CONTACT | Ref. |  | E | Contact | *Description not provided in the model.* | CON01 |
| DESTINATIONADDRESS | String |  | E |  | *Description not provided in the model.* |  |

Previous: [Security and configuration](exchange-model-security-and-configuration.md)

Next: [Appendices](appendices.md)

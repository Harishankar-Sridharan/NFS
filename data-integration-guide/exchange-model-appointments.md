---
description: "Exchange model reference: entities and fields of the Appointments domain."
---

# Appointments

## Appointment

Definition of an appointment.

**Identifier:** APPOINTMENTID · **Required:** APPOINTMENTID, CUSTOMERID

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| APPOINTMENTID | ID | Yes | I/E |  | Appointment identifier | ITV\_001 |
| CUSTOMERID | Ref. | Yes | I/E | Customer | Site/customer identifier. |  |
| TASKTYPES | Ref. list |  | I/E | Intervention type | List of the intervention types to perform | TT\_001;TT\_002 |
| ADDRESS | Address |  | I/E |  | Postal address of the appointment (street + street number). It can be inherited from the site/customer. | 66 avenue du Maine |
| CITY | Address |  | I/E |  | City of the appointment address. It can be inherited from the site/customer. | PARIS |
| CODEZONE | Address |  | I/E |  | Postcode of the appointment. It can be inherited from the site/customer. | 75014 |
| ADDRESSINFO | Address |  | I/E |  | Additional address information for the appointment. It can be inherited from the site/customer. | 3ème étage, porte droite |
| COUNTRY | Address |  | I/E |  | ISO country code. It can be inherited from the site/customer. | FR, UK, DE, SP, CH etc |
| X | X coord. |  | I/E |  | X coordinate of the appointment (from geocoding, projected on a map). It can be inherited from the site/customer. | 258470.17 |
| Y | Y coord. |  | I/E |  | Y coordinate of the appointment (from geocoding, projected on a map). It can be inherited from the site/customer. | 6247669.8 |
| XGEO | Longitude |  | I/E |  | Geographic longitude of the appointment (GPS position). It can be inherited from the site/customer. | 2.32168 |
| YGEO | Latitude |  | I/E |  | Geographic latitude of the appointment (GPS position). It can be inherited from the site/customer. | 48.83928 |
| PRIORITY | Integer |  | I/E |  | Priority associated with the appointment, between 0 and 100. It can be inherited from the site/customer. | 50 ; default: 0 (meaning no priority) |
| REQUIREDRESOURCES | Ref. list |  | I/E | Human resource | List of the field workers required to perform this appointment. It can be inherited from the site/customer. |  |
| REFUSEDRESOURCES | Ref. list |  | I/E | Human resource | List of the field workers refused for this appointment. It can be inherited from the site/customer. |  |
| FILLER1 … FILLER5 | Text |  | I/E |  | Free data field of type text (alphanumeric). It can be inherited from the site/customer. (series of 5 fields) |  |
| QUANTITY1 … QUANTITY5 | Real |  | I/E |  | Free data field of type number (real). It can be inherited from the site/customer. (series of 5 fields) | -100.50 |
| DURATION | Duration |  | I/E |  | Estimated duration of this appointment, in minutes. | 120 |
| DATEMINBEGIN | Date (start) |  | I/E |  | Start date of the period during which this appointment can be performed | DD/MM/YYYY |
| DATEMAXEND | Date (end) |  | I/E |  | End date of the period during which this appointment can be performed | DD/MM/YYYY |
| TIMEMINBEGIN | Time |  | I/E |  | Start time of the period during which this appointment can be performed (on the first day of the period) | HH:MM |
| TIMEMAXEND | Time |  | I/E |  | End time of the period during which this appointment can be performed (on the last day of the period) | HH:MM |
| WAYBILLCOMMENTS | Text |  | I/E |  | Comment on this appointment. This comment is published on the route sheet. |  |
| ENTRYHRID | Ref. |  | E | Human resource | Identifier of the resource that created this appointment | 1 |
| AREAID | Ref. |  | I/E | Region | Region this appointment belongs to | REG\_001 |
| PROJECTID | Ref. |  | I/E | Project | Project this appointment belongs to | PRJ\_001 |
| WORKSITEID | Ref. |  | I/E | Work site | Agency this appointment belongs to | WKS\_001 |
| QUALIFICATIONS | Ref. list |  | I/E | Skill | List of the skills required to perform this appointment | QUA\_001;QUA\_002 |
| VALIDATIONHRID | Ref. |  | I/E | Human resource | Identifier of the resource that confirmed this appointment | TECH\_001 |
| REQUESTEDMANPOWER | Integer |  | I/E |  | Number of field workers required to perform this appointment (min 1, max 10) | 1 |
| TURNOVER | Real |  | I/E |  | Objective value to accumulate to reach the objective | 27 |
| CALLCOUNT | Integer |  | I/E |  | Counter of phone calls related to this appointment | 5 |
| REPORT | Text |  | I/E |  | Completion report of this appointment |  |
| INTERNALCOMMENT | Text |  | I/E |  | Internal comment on this appointment. This comment is not published on the route sheet. |  |
| FIXED\_STARTDATE | Date |  | I/E |  | Fixed date of this appointment | DD/MM/YYYY |
| WISHEDRESOURCES | Ref. list |  | I/E | Human resource | List of the field workers preferred to perform this appointment. It can be inherited from the site/customer. | |
| STATUS | String |  | I/E |  | Appointment status (linked to the lifecycle. 21: Requested, 2: Planned, 30: Booked, 31: Confirmed, 10: Abandoned, 6: Suspended, 3: Completed. The following statuses are available on export only: 12: Unscheduled, 33: Moved, 35: Unplanned) |  |
| ASSIGNEDRESOURCES | Ref. list |  | I/E | Human resource | List of the field workers assigned to this appointment once scheduling is done | TECH\_001;TECH\_002 |
| DATEAPPOINTMENT | Date |  | I/E |  | Date of the visit as known in Nomadia Field Service | DD/MM/YYYY |
| TIMEAPPOINTMENT | Time |  | I/E |  | Start time of the visit as known in Nomadia Field Service | HH:MM |
| TIMEAPPOINTMENT\_END | Time |  | I/E |  | End time of the visit as known in Nomadia Field Service (different from the start time + duration when the visit straddles the lunch break) | HH:MM |
| ACTION | String |  | I/E |  | Technical field that triggers an action after the appointment is imported ("SCHEDULE": triggers an optimized slot search for this appointment after its import, "CLEAR\_NOTIFICATIONS": clears the appointment notifications, "OUTSOURCE": to outsource to a subcontractor, "INSOURCE": to remove the subcontractor reference, "SEARCH\_PERIODIC": to look up a periodic appointment whose id is unknown, by providing its customer id as well as the date and the status, "DELETE": to physically delete an appointment, "CLEAR\_ACHIEVEMENTS": to clear the completions of an appointment, "CLEAR\_ACHIEVEMENTS\_BY\_DAY": to clear and replace the completions of the same day as the start date of the new completion) |  |
| DATETIME\_MINBEGIN | Date-time |  | I/E |  | Start date/time of the period during which this appointment can be performed | DD/MM/YYYY HH:MM |
| DATETIME\_MAXEND | Date-time |  | I/E |  | End date/time of the period during which this appointment can be performed | DD/MM/YYYY HH:MM |
| DATETIME\_APPOINTMENT | Date-time |  | I/E |  | Start date and time of the visit as known in Nomadia Field Service | DD/MM/YYYY HH:MM |
| DATETIME\_APPOINTMENT\_END | Date-time |  | I/E |  | End date and time of the visit as known in Nomadia Field Service (the end date can differ from the start date if the visit spans several days) | DD/MM/YYYY HH:MM |
| TIME\_FROM\_PREVIOUS | Time |  | E |  | Travel time to reach this visit from the previous one (minutes) | 23 |
| TIME\_TO\_NEXT | Time |  | E |  | Travel time to go from this visit to the next one (minutes) | 23 |
| DISTANCE\_FROM\_PREVIOUS | Integer |  | E |  | Distance to reach this visit from the previous one (meters) | 12050 |
| DISTANCE\_TO\_NEXT | Integer |  | E |  | Distance to go from this visit to the next one (meters) | 12050 |
| DATEAPPOINTMENT\_END | Date |  | I/E |  | End of the appointment date | DD/MM/YYYY |
| TIMEMAXBEGIN | Time |  | I/E |  | Latest start time of the appointment | HH:MM |
| CHAINCONSTRAINTNAME | String |  | I/E |  | Identifier of the constraint chain this appointment is attached to |  |
| CHAINCONSTRAINTMINDELAY | String |  | I/E |  | Minimum spacing between 2 visits linked by this constraint chain (-1: undefined, 0: the same day, 1: the next day, 2: the day after next...) |  |
| CHAINCONSTRAINTMAXDELAY | String |  | I/E |  | Maximum spacing between 2 visits linked by this constraint chain (-1: undefined, 0: the same day, 1: 1 day apart at most, 2: 2 days apart at most...) |  |
| CHAINCONSTRAINTORDER | String |  | I/E |  | Order number of the appointment when it is in a constraint chain whose appointments must be performed in a defined order. Two appointments of the same chain can have the same order number if they are interchangeable | 1 |
| CHAINCONSTRAINTKIND | String |  | I/E |  | Type of the constraint chain. These types are predefined in Nomadia Field Service (0: undefined, 1: spacing, 2: same resource, 4: indivisible, 8: maximum spacing relative to the first, 16: minimum spacing relative to the first, 14: circuit) | 1 |
| ASSIGNEDRESSOURCES | Ref. list |  | I/E | Human resource | List of the resources the appointment was assigned to after optimization | TECH\_001 |
| XYNMEA | NMEA coord. |  | E |  | Geographic long/lat position of the start of the appointment (NMEA sentence used by some GPS devices) |  |
| TODONEXTID | Ref. |  | I/E | ToDoNextType | Identifier of the predefined item indicating the follow-up to give to this appointment |  |
| LOGICAL1 … LOGICAL5 | Boolean |  | I/E |  | Free data field of type yes/no (Boolean) 1/0 or O/N or true/false. It can be inherited from the site/customer. (series of 5 fields) | 1 |
| GEOCODING\_TYPE | Geocoding |  | E |  | Geocoding type of the address (1: to the city, 2: to the street, 3: to the approximate street number, 4: to the exact street number, 5: geopositioned) | 4 |
| GEOCODING\_SCORE | Geocoding |  | E |  | Geocoding score of the address, between 0.0 and 1.0 | 0.855 |
| ANNOUNCED\_STARTDATE | Date (start) |  | I/E |  | Proposed date for the start of the appointment. Information obtained after scheduling (DD/MM/YYYY) | DD/MM/YYYY |
| ANNOUNCED\_ENDDATE | Date (end) |  | I/E |  | Proposed date for the end of the appointment. Information obtained after scheduling (DD/MM/YYYY) | DD/MM/YYYY |
| ANNOUNCED\_STARTTIME | Time |  | E |  | Rounded time of the proposed start slot of the appointment. Information obtained after scheduling (HH:MM) | HH:MM |
| ANNOUNCED\_ENDTIME | Time |  | E |  | Rounded time of the proposed end slot of the appointment. Information obtained after scheduling (HH:MM) | HH:MM |
| ANNOUNCED\_STARTDATETIME | Date-time |  | I/E |  | Rounded date/time of the proposed start slot of the appointment. Information obtained after scheduling (DD/MM/YYYY HH:MM) | DD/MM/YYYY HH:MM |
| ANNOUNCED\_ENDDATETIME | Date-time |  | I/E |  | Rounded date/time of the proposed end slot of the appointment. Information obtained after scheduling (DD/MM/YYYY HH:MM) | DD/MM/YYYY HH:MM |
| ACHIEVEMENT\_STARTDATE | Date |  | I/E |  | Reported date of the start of the appointment. Information reported from the field (DD/MM/YYYY) | DD/MM/YYYY |
| ACHIEVEMENT\_ENDDATE | Date |  | I/E |  | Reported date of the end of the appointment. Information reported from the field (DD/MM/YYYY) | DD/MM/YYYY |
| ACHIEVEMENT\_STARTTIME | Time |  | E |  | Reported time of the start of the appointment. Information reported from the field (HH:MM) | HH:MM |
| ACHIEVEMENT\_ENDTIME | Time |  | E |  | Reported time of the end of the appointment. Information reported from the field (HH:MM) | HH:MM |
| ACHIEVEMENT\_STARTDATETIME | Date-time |  | I/E |  | Reported date/time of the start of the appointment. Information reported from the field (DD/MM/YYYY HH:MM) | DD/MM/YYYY HH:MM |
| ACHIEVEMENT\_ENDDATETIME | Date-time |  | I/E |  | Reported date/time of the end of the appointment. Information reported from the field (DD/MM/YYYY HH:MM) | DD/MM/YYYY HH:MM |
| ACHIEVEMENT\_DURATION | Duration |  | I/E |  | Actual duration of the appointment reported after completion. Information reported from the field (minutes) | 180 |
| ACHIEVEMENT\_RESOURCES | Ref. list |  | I/E | Human resource | List of the resources reported as having performed the appointment. Information reported from the field | TECH\_001;TECH\_002 |
| COMPLETIONID | Ref. |  | I/E | CompletionType | Identifier of the predefined item indicating which action was taken when this appointment was completed |  |
| DATEENTRY | Date |  | E |  | Date the appointment was created in Nomadia Field Service (or import date) | 01/01/2012 |
| TIMEENTRY | Time |  | E |  | Time the appointment was created in Nomadia Field Service (or import time) | 09:00 |
| VALIDATIONDATE | Date |  | I/E |  | Date the appointment was confirmed | DD/MM/YYYY |
| EXTRAFILLER1 … EXTRAFILLER50 | Text |  | I/E |  | Free data field of type text (alphanumeric) (series of 50 fields) |  |
| EXTRAQUANTITY1 … EXTRAQUANTITY15 | Real |  | I/E |  | Free data field of type number (real) (series of 15 fields) | -100.50 |
| EXTRALOGICAL1 … EXTRALOGICAL15 | Boolean |  | I/E |  | Free data field of type yes/no (Boolean) 1/0 or O/N or true/false (series of 15 fields) | 1 |
| TOTALINCOMINGTIME | Integer |  | E |  | Travel time required to reach this appointment (cumulated time if the appointment is placed over several days) (minutes) | 90 |
| TOTALOUTGOINGTIME | Integer |  | E |  | Travel time required to leave this appointment and go to the next one (cumulated time if the appointment is placed over several days) (minutes) | 90 |
| TOTALINCOMINGDISTANCE | Integer |  | E |  | Distance traveled to reach this appointment (cumulated distance if the appointment is placed over several days) (meters) | 12520 |
| TOTALOUTGOINGDISTANCE | Integer |  | E |  | Distance traveled to leave this appointment and go to the next one (cumulated distance if the appointment is placed over several days) (meters) | 12520 |
| NUMBEROFSLOTS | Integer |  | E |  | Number of slots splitting the appointment over several days and on either side of the lunch break once it is scheduled | 1 |
| NUMBEROFDAYS | Integer |  | E |  | Number of days over which the appointment is spread once it is scheduled | 1 |
| NUMBEROFINCOMINGMOVES | Integer |  | E |  | Number of trips to reach this appointment (1 per scheduled day, except when overnight stays are nearby) | 1 |
| NUMBEROFOUTGOINGMOVES | Integer |  | E |  | Number of trips to leave this appointment and go to the next one (1 per scheduled day, except when overnight stays are nearby) | 1 |
| EXTAPPLICATIONENTRY | String |  | I/E |  | Defines the name of the third-party application that issued the appointment. This information can be used in Circulation to redirect the modification notifications of this appointment to the matching third-party application |  |
| MEETING | Boolean |  | I/E |  | Indicates whether the task involves a meeting time agreed with a third party. If the value is "true", the appointment time cannot slip once it is scheduled | false ; default: false |
| ADDRESS2 | Address |  | I/E |  | Postal address of the appointment (street + street number) | 66 avenue du Maine |
| CITY2 | Address |  | I/E |  | City of the arrival address of the appointment. | PARIS |
| CODEZONE2 | Address |  | I/E |  | Postcode of the end of the appointment | 75014 |
| ADDRESSINFO2 | Address |  | I/E |  | Additional address information for the appointment | 3ème étage, porte droite |
| COUNTRY2 | Address |  | I/E |  | ISO country code of the end of the appointment | FR, UK, DE, SP, CH etc. |
| X2 | X coord. |  | I/E |  | X coordinate of the end of the appointment (from geocoding, projected on a map) | 258470.17 |
| Y2 | Y coord. |  | I/E |  | Y coordinate of the end of the appointment (from geocoding, projected on a map) | 6247669.8 |
| XGEO2 | Longitude |  | I/E |  | Geographic longitude of the end of the appointment (GPS position) | 2.32168 |
| YGEO2 | Latitude |  | I/E |  | Geographic latitude of the end of the appointment (GPS position) | 48.83928 |
| XYNMEA2 | NMEA coord. |  | E |  | Geographic long/lat position of the end of the appointment (NMEA sentence used by some GPS devices) |  |
| GEOCODING\_TYPE2 | Geocoding |  | E |  | Geocoding of the arrival address (1: to the city, 2: to the street, 3: to the approximate number, 4: to the exact number, 5: geopositioned) | 4 |
| GEOCODING\_SCORE2 | Geocoding |  | E |  | Geocoding score of the address, between 0.0 and 1.0 | 0,855 |
| PROGRESSIONSTEP | String |  | I/E |  | Progression step in the scheduling lifecycle. Possible values (code or string accepted): 0:scheduling [to be scheduled] (default), 5:back\_scheduling [scheduled by the back office], 10:ongoing [in progress], 15:partially\_done [partially done], 20:done [done], 50:completed [completed], 100:closed [closed] | 10 or ONGOING or ongoing (to indicate that the appointment is already in progress)… |
| NOTIFICATIONSTATUS | String |  | I/E |  | Status of the last notification to the assigned resource, can be (code or string accepted): 0:none [none] (default), 1:sent [sent], 2:received [received], 3:accepted [accepted], 4:refused [refused] | 1 ; default: 0 |
| NOTIFICATIONRESOURCES | Ref. list |  | I/E | Human resource | Identifier(s) of the notified assigned resource(s) |  |
| DESCRIPTION | String |  | I/E |  | Comment describing this appointment |  |
| BUILDING | Address |  | I/E |  | Building name | Bat. A |
| INITIALINPUT | Address |  | E |  | Initial address (address + postcode + city) | 66 avenue du Maine 75014 PARIS |
| MACROSTATUS | String |  | I/E |  | Macro-status |  |
| DISTRICT | Address |  | I/E |  | Department |  |
| DISTRICT2 | Address |  | I/E |  | District2 |  |
| ACHIEVEMENT\_STATUS | String |  | I/E |  | Completion status characterizing the completion in progress (possible values: STATUS\_STARTED = 1; STATUS\_STOPPED = 2; STATUS\_RESUMED = 3; STATUS\_TERMINATED = 4; STATUS\_TRIP\_STARTED = 5; STATUS\_TRIP\_TERMINATED = 6; STATUS\_TRIP\_STOPPED = 7; STATUS\_TRIP\_RESUMED = 8; STATUS\_UNSUCCESSFULL = 9; STATUS\_TRIP\_UNSUCCESSFULL = 10;) | 1 |
| EXPECTEDDATE | Date |  | I/E |  | The expected date is used preferentially to place this appointment | default: 2013/01/15 |
| PICKUPDELIVERYTYPE | String |  | I/E |  | The pickup/delivery link that applies to the appointment | PICKUP/DELIVERY/1/2 ; default: 0 |
| SUCCESSORID | Ref. |  | I/E | Appointment | Next appointment id relative to the current appointment | APP\_002 |
| PREDECESSORID | Ref. |  | I/E | Appointment | Previous appointment id relative to the current appointment | APP\_001 |
| LINKEDID | Ref. |  | I/E | Appointment | Next or previous Pickup / Delivery appointment id (determined by the Pickup / Delivery type) |  |
| NOTIFICATIONRECEPTIONDATETIME | Date-time |  | I/E |  | Time at which the assigned field worker received the notification |  |
| DETAILSLOGICAL1 … DETAILSLOGICAL15 | Boolean |  | I/E | Appointment detail | List of the appointment details for which logical property 1 is true (series of 15 fields) | DETAIL1,DETAIL3,DETAIL8 |
| TASKTYPEDETAILS | Ref. list |  | I | TaskTypeDetail | List of the appointment details to use to create the information for a new appointment.<br/>Newly created appointments will have the same extref as the original tasktype information. | DETAIL1,DETAIL3,DETAIL8 |
| EXPECTEDTIME | Time |  | I/E |  | The expected time is used preferentially to schedule the appointment | 11:00 ; default: 0 |
| EXPECTEDDATETIME | Date-time |  | I/E |  | The expected date is used preferentially to place this appointment | 2014/08/20 11:00 |
| PICKUPDELIVERYID | Ref. |  | I/E | Appointment | Pickup/delivery id |  |
| PICKUPDELIVERYMAXSPACING | Duration |  | I/E |  | Maximum duration between the pickup and the delivery |  |
| LOADING | Real |  | I/E |  | Load carried |  |
| MARKED | Boolean |  | I/E |  | Appointment flag used to give it focus (search criterion, display mode) |  |
| ACHIEVEMENT\_COMINGTRIPDURATION | Duration |  | E |  | Reported duration of the outbound trip to the appointment. Data collected on site (minutes) | 45 |
| DAILYSTARTTIMEMIN | Time |  | I/E |  | Earliest time from which an appointment can be placed |  |
| DAILYSTARTTIMEMAX | Time |  | I/E |  | Latest time at which an appointment can be placed |  |
| LISTOFSLOTS | Text |  | E |  | Ordered list of slot start and end dates/times, separated by the "list of values" separator | "2014/01/01 10:30,2014/01/01 12:00,2014/01/01 14:00,2014/01/01 16:00,2014/01/… |
| SLIPPINGINTERVALDURATION | Duration |  | I/E |  | Duration of the slipping interval | 45 |
| MARK | Real |  | I/E |  | - "-8888" is an appointment placed by the batch engine (GCDispatcher) - "-11111" is an appointment placed in MANUAL placement / optimization that violates one or more constraints (= forced appointment) - "-9999" is an appointment placed in MANUAL placement / optimization without forcing - score >= 0: appointment placed by the real-time optimization engine |  |
| ISREMOTEWORKING | Boolean |  | I/E |  | Is the work remote? | 0 or 1 ; default: 0 |
| REMOTEWORKMODEL | String |  | I/E |  | Remote work model | DURING\_LOCALIZED\_JOB\_PERIODS or DURING\_WORKING\_HOURS ; default: DURING\_LOCALI… |
| EMERGENCY | Boolean |  | I/E |  | Urgent | Free data field of type yes/no (Boolean) 1/0 or O/N or true/false |
| IMPORTANT | Boolean |  | I/E |  | Important | Free data field of type yes/no (Boolean) 1/0 or O/N or true/false |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| EXTRADATE1 … EXTRADATE15 | Date |  | I/E |  | Free data field of type Date (series of 15 fields) | 16/01/2012 |
| EXTRADATETIME1 … EXTRADATETIME15 | Date-time |  | I/E |  | Free data field of type Date/Time (same date as EXTRADATE1) (series of 15 fields) | 2012/01/16 08:00 |
| APPOINTMENTDETAILS | Ref. list |  | E | Appointment detail | List of appointment details for this appointment <br/>(note: appointment detail export links are only possible when the appointment detail extrefs are unique, <br/>which is not possible when they are imported from tasktype information) | DETAIL1,DETAIL3,DETAIL8 |
| ASSIGNEDLEADERHRID | Ref. |  | I/E | Human resource | Identifier of the lead among the assigned field workers, when there are several (requested\_manpower strictly positive). This is declarative only and is ignored by the scheduling process | TECH\_001 |
| ACHIEVEMENTLEADERHRID | Ref. |  | I/E | Human resource | Identifier of the lead among the field workers who performed the task, when there are several (requested\_manpower strictly positive). This is declarative only and is ignored by the scheduling process | TECH\_001 |
| ACHIEVEMENT\_X\_START | Real |  | I/E |  | X coordinate of the start of the completion (projected on a map) | 258470.17 |
| ACHIEVEMENT\_Y\_START | Real |  | I/E |  | Y coordinate of the start of the completion (projected on a map) | 6247669.8 |
| ACHIEVEMENT\_X\_END | Real |  | I/E |  | X coordinate of the end of the completion (projected on a map) | 258470.17 |
| ACHIEVEMENT\_Y\_END | Real |  | I/E |  | Y coordinate of the end of the completion (projected on a map) | 6247669.8 |
| ACHIEVEMENT\_XGEO\_START | Real |  | I/E |  | Longitude of the start of the completion (GPS data) | 2.32168 |
| ACHIEVEMENT\_YGEO\_START | Real |  | I/E |  | Latitude of the start of the completion (GPS data) | 48.83928 |
| ACHIEVEMENT\_XGEO\_END | Real |  | I/E |  | Longitude of the end of the completion (GPS data) | 2.32168 |
| ACHIEVEMENT\_YGEO\_END | Real |  | I/E |  | Latitude of the end of the completion (GPS data) | 48.83928 |
| ACHIEVEMENT\_SPEED\_START | Real |  | I/E |  | Speed at the start of the completion | 80 |
| ACHIEVEMENT\_SPEED\_END | Real |  | I/E |  | Speed at the end of the completion | 80 |
| ACHIEVEMENT\_BEARING\_START | Real |  | I/E |  | Bearing at the start of the completion | 80 |
| ACHIEVEMENT\_BEARING\_END | Real |  | I/E |  | Bearing at the end of the completion | 80 |
| ACHIEVEMENT\_ACCURACY\_START | Real |  | I/E |  | Accuracy at the start of the completion | 80 |
| ACHIEVEMENT\_ACCURACY\_END | Real |  | I/E |  | Accuracy at the end of the completion | 80 |
| ISOUTOFPROJECTCYCLE | Boolean |  | I/E |  | If true, indicates that the visit linked to a periodic project is an additional out-of-cycle visit and is not part of the periodic visits | 0 or 1 ; default: 0 |
| SUBCONTRACTORS (synonym: SUBCONTRACTORIDS) | Ref. list |  | I/E | SubContractor | Id of the subcontractor this appointment is outsourced to (use ACTION=OUTSOURCE to set it and STAZTUS=EXTERNALIZED) |  |
| OUTSOURCECOMMENT | Text |  | I/E |  | Outsourcing comment (use ACTION=OUTSOURCE and SUBCONTRACTORIDS to set this comment) |  |
| PRODUCTID | Ref. |  | I/E | Product | Product identifier | PRD01 |
| SUPPLYID | Ref. |  | I/E | Supply | Material identifier | SUP01 |
| BUILDING2 | Address |  | I/E |  | Building name | Bat. A |
| INITIALINPUT2 | Address |  | E |  | Initial address (address + postcode + city) | 66 avenue du Maine 75014 PARIS |
| ACCESSTIMEENTRY | Duration |  | I/E |  | Access time entry | 10 |
| ACCESSTIMEEXIT | Duration |  | I/E |  | Time to exit | 15 |
| DEPRECATEDID | Ref. |  | I | Appointment | Used to replace one appointment reference with another (when a key changes in the external reference data) | RV\_001 |
| LOADING2 | Real |  | I/E |  | Load carried |  |
| CREWIDS | Ref. list |  | I/E | Crew | Crew identifiers. | CR\_001,CR\_002 |
| OPTIMPARAMETERINFO | String |  | I/E |  | Name of the set of optimization parameters to use to schedule this appointment | default: generally empty, that is, using the default parameters … |
| FORMATEDSLOTS | String |  | I/E |  | List of field names and values for the internal data exchange related to appointment booking |  |
| APPOINTMENTDETAILCSVSET | CSV set |  | I/E |  | CSV set of appointment details<br/>(the CSVSET allows a CSV import of AppointmentDetail; it must be delimited by a textDelimiter,<br/>every value containing a textDelimiter must be enclosed in a double textDelimiter<br/>and every textDelimiter character present in a value must be escaped with 3 textDelimiters) | "APPOINTMENTDETAILID;APPOINTMENTID;FILLER1\r DETAIL\_001;APP\_001;Filler first … |
| REPORTURL\_PDF | Text |  | E |  | URL of the PDF report |  |
| REPORTURL\_DOC | Text |  | E |  | URL of the Word report |  |
| ACHIEVEMENT\_COMINGTRIPDISTANCE | Integer |  | I/E |  | Reported distance of the outbound trip to the appointment. Data collected on site (km) | 45 |

<!-- REVIEW: In the SUBCONTRACTORS row of the Appointment table, the source writes "STAZTUS=EXTERNALIZED" (probable typo for STATUS=EXTERNALIZED); kept as in the source. -->
<!-- REVIEW: Date format placeholders such as "JJ/MM/AAAAA" (extra A in DATEMINBEGIN and DATEMAXEND) were rendered as DD/MM/YYYY; examples of other formats (2013/01/15, 2014/08/20 11:00) are kept as in the source. -->

## AppointmentCustomer

Definition of an appointment at a customer or on a site. The Appointment and Customer fields are also required (for those that can be used, see Req.).

**Identifier:** APPOINTMENTCUSTOMERID · **Required:** APPOINTMENTCUSTOMERID

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| APPOINTMENTCUSTOMERID (synonym: APPOINTMENT\_CUSTOMER\_ID) | ID | Yes | I/E |  | Identifier shared between an appointment and its site/customer (to import them at the same time) |  |

## Appointment detail (AppointmentDetail)

Definition of an appointment detail.

**Identifier:** APPOINTMENTDETAILID · **Required:** APPOINTMENTDETAILID, APPOINTMENTID

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| APPOINTMENTDETAILID | ID | Yes | I/E |  | Appointment detail identifier | ITV\_001 |
| APPOINTMENTID | Ref. | Yes | I/E | Appointment | Appointment identifier | ITV\_001 |
| FILLER1 … FILLER50 | Text |  | I/E |  | Free data field of type text (alphanumeric) (series of 50 fields) |  |
| QUANTITY1 … QUANTITY15 | Real |  | I/E |  | Free data field of type number (real) (series of 15 fields) | -100.50 |
| LOGICAL1 … LOGICAL15 | Boolean |  | I/E |  | Free data field of type yes/no (Boolean) 1/0 or O/N or true/false (series of 15 fields) | 1 |
| DATE1 … DATE15 | Date |  | I/E |  | Free data field of type Date (series of 15 fields) | 16/01/2012 |
| DATETIME1 … DATETIME15 | Date-time |  | I/E |  | Free data field of type Date/Time (same date as DATE1) (series of 15 fields) | 2012/01/16 08:00 |
| PRODUCTID | Ref. |  | I/E | Product | Product identifier | PRD01 |
| SUPPLYID | Ref. |  | I/E | Supply | Equipment identifier | SUP01 |
| KIND | String |  | I/E |  | Kind |  |
| ACTIVE | String |  | I/E |  | Activation (1, "O", true) / Deactivation of the appointment detail (0, "N", false) | 1 ; default: 1 |
| LATITUDE1 … LATITUDE15 | Real |  | I/E |  | Latitude in decimal degrees (from geocoding, projected on the map) (series of 15 fields) | 47.8758 |
| LONGITUDE1 … LONGITUDE15 | Real |  | I/E |  | Longitude in decimal degrees (from geocoding, projected on the map) (series of 15 fields) | 7.32928 |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |
| PHOTOS | String |  | I/E |  | Comma-separated list of file names linked to the appointment details (uploaded through the multimedia service) | myFile1.jpg,myFile2.jpg |

## Completion slot (AchievementSlot)

Definition of the completion slots.

**Identifier:** ACHIEVEMENTSLOTID · **Required:** ACHIEVEMENTSLOTID, APPOINTMENTID

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| ACHIEVEMENTSLOTID | ID | Yes | I/E |  | Completion slot identifier |  |
| APPOINTMENTID | Ref. | Yes | I/E | Appointment | Appointment identifier | APP001 |
| DESCRIPTION | String |  | I/E |  | Description |  |
| STARTDATE | Date (start) |  | I/E |  | Start date of the slot | 2015/09/01 |
| ENDDATE | Date (end) |  | I/E |  | End date of the slot | 2015/09/01 |
| STARTTIME | Time |  | I/E |  | Start time of the slot | 09:00 |
| ENDTIME | Time |  | I/E |  | End time of the slot | 11:00 |
| STARTDATETIME | Date-time |  | I/E |  | Start date and time of the slot | 2015/09/01 09:00 |
| ENDDATETIME | Date-time |  | I/E |  | End date and time of the slot | 2015/09/01 11:00 |
| DURATION | Duration |  | I/E |  | Time spent | 01:00 |
| RESOURCES | Ref. list |  | I/E | Human resource | List of resources |  |
| STATUS | String |  | I/E |  | Completion status |  |
| COMINGTRIPDURATION | Duration |  | I/E |  | Trip duration |  |
| COMINGTRIPDISTANCE | Integer |  | I/E |  | Trip distance |  |
| RESOURCEID | Ref. |  | I/E | Human resource | Resource id identifier |  |
| VALIDATIONRESOURCEID | Ref. |  | I/E | Human resource | Validation resource id identifier |  |
| FILLER1 … FILLER10 | Text |  | I/E |  | Free data field of type text (alphanumeric) (series of 10 fields) |  |
| QUANTITY1 … QUANTITY10 | Real |  | I/E |  | Free data field of type number (real) (series of 10 fields) | -100.50 |
| LOGICAL1 … LOGICAL10 | Boolean |  | I/E |  | Free data field of type yes/no (Boolean) 1/0 or O/N or true/false (series of 10 fields) | 1 |
| DATE1 … DATE10 | Date |  | I/E |  | Free data field of type Date (series of 10 fields) | 16/01/2012 |
| DATETIME1 … DATETIME10 | Date-time |  | I/E |  | Free data field of type Date/Time (same date as DATE1) (series of 10 fields) | 2012/01/16 08:00 |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |
| ACHIEVEMENT\_X\_START | Real |  | I/E |  | X coordinate of the start of the completion (projected on a map) | 258470.17 |
| ACHIEVEMENT\_Y\_START | Real |  | I/E |  | Y coordinate of the start of the completion (projected on a map) | 6247669.8 |
| ACHIEVEMENT\_X\_END | Real |  | I/E |  | X coordinate of the end of the completion (projected on a map) | 258470.17 |
| ACHIEVEMENT\_Y\_END | Real |  | I/E |  | Y coordinate of the end of the completion (projected on a map) | 6247669.8 |
| ACHIEVEMENT\_XGEO\_START | Real |  | I/E |  | Longitude of the start of the completion (GPS data) | 2.32168 |
| ACHIEVEMENT\_YGEO\_START | Real |  | I/E |  | Latitude of the start of the completion (GPS data) | 48.83928 |
| ACHIEVEMENT\_XGEO\_END | Real |  | I/E |  | Longitude of the end of the completion (GPS data) | 2.32168 |
| ACHIEVEMENT\_YGEO\_END | Real |  | I/E |  | Latitude of the end of the completion (GPS data) | 48.83928 |
| ACHIEVEMENT\_SPEED\_START | Real |  | I/E |  | Speed at the start of the completion | 80 |
| ACHIEVEMENT\_SPEED\_END | Real |  | I/E |  | Speed at the end of the completion | 80 |
| ACHIEVEMENT\_BEARING\_START | Real |  | I/E |  | Bearing at the start of the completion | 80 |
| ACHIEVEMENT\_BEARING\_END | Real |  | I/E |  | Bearing at the end of the completion | 80 |
| ACHIEVEMENT\_ACCURACY\_START | Real |  | I/E |  | Accuracy at the start of the completion | 80 |
| ACHIEVEMENT\_ACCURACY\_END | Real |  | I/E |  | Accuracy at the end of the completion | 80 |

## Parcel

Definition of the details of a parcel.

**Identifier:** PARCELID · **Required:** PARCELID, APPOINTMENTID, QRCODE

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| PARCELID | ID | Yes | I/E |  | Parcel identifier | PARCEL\_ID01 |
| APPOINTMENTID | Ref. | Yes | I/E | Appointment | Appointment identifier | ITV\_001 |
| QRCODE (synonym: FILLER1) | String | Yes | I/E |  | QR code | QR102456 |
| KIND | String |  | I/E |  | PARCEL | PARCEL |
| STATUS (synonym: FILLER2) | String |  | I/E |  | Parcel delivery status | PICKUPFROMDEPOT, DELIVERYTOCUSTOMER,PICKUPFROMCUSTOMER,PICKUPFROMCOLLEAGUE,DE… |
| ORDER (synonym: FILLER3) | String |  | I/E |  | *Description not provided in the model.* |  |
| DESCRIPTION (synonym: FILLER4) | String |  | I/E |  | Description of the parcel |  |
| COMMENT (synonym: FILLER5) | String |  | I/E |  | Comments about the pickup / the delivery |  |
| ACTIVE | String |  | I/E |  | Activation (1,"O",true) / Deactivation of the unavailability (0,"N",false) | 1 ; default: 1 |
| DATETIMEPICKUPFROMDEPOT (synonym: DATE1) | Date-time |  | E |  | Date and time of pickup from the depot | 22/03/2018 13:30 |
| LONGITUDEPICKUPFROMDEPOT (synonym: LONGITUDE1) | Y coord. |  | E |  | Longitude in decimal degrees of the depot | 7.32928 |
| LATITUDEPICKUPFROMDEPOT (synonym: LATITUDE1) | X coord. |  | E |  | Latitude in decimal degrees of the depot | 47.8758 |
| DATETIMEDELIVERYTOCUSTOMER (synonym: DATE2) | Date-time |  | E |  | Date and time of delivery to the customer | 22/03/2018 13:30 |
| LONGITUDEDELIVERYTOCUSTOMER (synonym: LONGITUDE2) | Y coord. |  | E |  | Longitude in decimal degrees of the customer / site | 7.32928 |
| LATITUDEDELIVERYTOCUSTOMER (synonym: LATITUDE2) | X coord. |  | E |  | Latitude in decimal degrees of the customer | 47.8758 |
| DATETIMEPICKUPFROMCUSTOMER (synonym: DATE3) | Date-time |  | E |  | Date and time of pickup from the customer | 22/03/2018 13:30 |
| LONGITUDEPICKUPFROMCUSTOMER (synonym: LONGITUDE3) | Y coord. |  | E |  | Longitude in decimal degrees of the customer / site | 7.32928 |
| LATITUDEPICKUPFROMCUSTOMER (synonym: LATITUDE3) | X coord. |  | E |  | Latitude in decimal degrees of the customer / site | 47.8758 |
| DATETIMEDELIVERYTODEPOT (synonym: DATE4) | Date-time |  | E |  | Date and time of delivery to the depot | 22/03/2018 13:30 |
| LONGITUDEDELIVERYTODEPOT (synonym: LONGITUDE4) | Y coord. |  | E |  | Longitude in decimal degrees of the depot | 7.32928 |
| LATITUDEDELIVERYTODEPOT (synonym: LATITUDE4) | X coord. |  | E |  | Latitude in decimal degrees of the depot | 47.8758 |
| DATETIMEDELIVERYTOCOLLEAGUE (synonym: DATE5) | Date-time |  | E |  | Date and time of delivery to the colleague | 22/03/2018 13:30 |
| LONGITUDEDELIVERYTOCOLLEAGUE (synonym: LONGITUDE5) | Y coord. |  | E |  | Longitude in decimal degrees of the colleague | 7.32928 |
| LATITUDEDELIVERYTOCOLLEAGUE (synonym: LATITUDE5) | X coord. |  | E |  | Latitude in decimal degrees of the colleague | 47.8758 |
| DATETIMEPICKUPFROMCOLLEAGUE (synonym: DATE6) | Date-time |  | E |  | Date and time of pickup from the colleague | 22/03/2018 13:30 |
| LONGITUDEPICKUPFROMCOLLEAGUE (synonym: LONGITUDE6) | Y coord. |  | E |  | Longitude in decimal degrees of the colleague | 7.32928 |
| LATITUDEPICKUPFROMCOLLEAGUE (synonym: LATITUDE6) | X coord. |  | E |  | Latitude in decimal degrees of the colleague | 47.8758 |
| PHOTOS | String |  | I/E |  | Comma-separated list of file names linked to the appointment details (uploaded through the multimedia service) | monFichier1.jpg,monFichier2.jpg |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |

## Grouped pickup and delivery (GroupedPickupDelivery)

Definition of a pair of appointments for pickup and delivery.

**Identifier:** — · **Required:** none

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| PICKUPDELIVERYID (synonym: PICKUP\_DELIVERY\_ID) | Ref. |  | I | Appointment | Pickup/delivery id |  |
| PICKUP\_CUSTOMERID | Ref. |  | I | Customer | Pickup customer id |  |
| PICKUP\_ADDRESS | Address |  | I |  | Pickup address |  |
| PICKUP\_CITY | Address |  | I |  | Pickup city |  |
| PICKUP\_CODEZONE | Address |  | I |  | Pickup postcode |  |
| PICKUP\_ADDRESSINFO | Address |  | I |  | Pickup addressinfo |  |
| PICKUP\_COUNTRY | Address |  | I |  | Pickup country |  |
| PICKUP\_X | X coord. |  | I |  | Pickup X coordinate |  |
| PICKUP\_Y | Y coord. |  | I |  | Pickup Y coordinate |  |
| PICKUP\_XGEO | Longitude |  | I |  | Pickup longitude |  |
| PICKUP\_YGEO | Latitude |  | I |  | Pickup latitude |  |
| PICKUP\_XYNMEA | NMEA coord. |  | I |  | Geographic long/lat location of the pickup (NMEA sentence used by some GPS devices) |  |
| PICKUP\_BUILDING | Address |  | I |  | Pickup building |  |
| PICKUP\_INITIALINPUT | Address |  | I |  | Initial address (address + postcode + city) | 66 avenue du Maine 75014 PARIS |
| PICKUP\_DISTRICT | Address |  | I |  | Pickup sector |  |
| PICKUP\_GEOCODING\_TYPE | Geocoding |  | I |  | Geocoding type of the address (1: to the city, 2: to the street, 3: to the approximate street number, 4: to the exact street number, 5: geopositioned) | 4 |
| PICKUP\_GEOCODING\_SCORE | Geocoding |  | I |  | Geocoding score of the address, between 0.0 and 1.0 | 0,855 |
| DELIVERY\_CUSTOMERID | Ref. |  | I | Customer | Delivery customer id |  |
| DELIVERY\_ADDRESS | Address |  | I |  | Delivery address |  |
| DELIVERY\_CITY | Address |  | I |  | Delivery city |  |
| DELIVERY\_CODEZONE | Address |  | I |  | Delivery postcode |  |
| DELIVERY\_ADDRESSINFO | Address |  | I |  | Delivery addressinfo |  |
| DELIVERY\_COUNTRY | Address |  | I |  | Delivery country |  |
| DELIVERY\_X | X coord. |  | I |  | Delivery X coordinate |  |
| DELIVERY\_Y | Y coord. |  | I |  | Delivery Y coordinate |  |
| DELIVERY\_XGEO | Longitude |  | I |  | Delivery longitude |  |
| DELIVERY\_YGEO | Latitude |  | I |  | Delivery latitude |  |
| DELIVERY\_XYNMEA | NMEA coord. |  | I |  | Geographic long/lat location of the delivery (NMEA sentence used by some GPS devices) |  |
| DELIVERY\_BUILDING | Address |  | I |  | Delivery building |  |
| DELIVERY\_INITIALINPUT | Address |  | I |  | Initial address (address + postcode + city) | 66 avenue du Maine 75014 PARIS |
| DELIVERY\_DISTRICT | Address |  | I |  | Delivery sector |  |
| DELIVERY\_GEOCODING\_TYPE | Geocoding |  | I |  | Geocoding type of the address (1: to the city, 2: to the street, 3: to the approximate street number, 4: to the exact street number, 5: geopositioned) | 4 |
| PICKUP\_GEOCODING\_SCORE | Geocoding |  | I |  | Geocoding score of the address, between 0.0 and 1.0 | 0,855 |

<!-- REVIEW: In the GroupedPickupDelivery table, the last row is named PICKUP_GEOCODING_SCORE (a duplicate of the earlier row), probably DELIVERY_GEOCODING_SCORE; kept as in the source. -->

## Milestone (AgendaMarker)

Definition of the milestone.

**Identifier:** AGENDAMARKERID · **Required:** AGENDAMARKERID

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| AGENDAMARKERID | ID | Yes | I/E |  | Milestone identifier | HR1-20141023-BD etc. |
| AGENDAMARKERNAME | String |  | I/E |  | Name of the milestone as the user sees it |  |
| AGENDAMARKERRESOURCE | Ref. |  | I/E | Human resource | Identifier of the field worker linked to the milestone |  |
| AGENDAMARKERKIND | String |  | I/E |  | Milestone type (0:DAY\_BEGINNING,1:DAY\_ENDING,2:APPOINTMENT\_PROMISE,3:CALL,4:MINOR\_ALERT,5:MAJOR\_ALERT,6:APPOINTMENT\_GOINGTO,7:APPOINTMENT\_ONSITE,8:APPOINTMENT\_REALIZED) |  |
| DESCRIPTION | String |  | I/E |  | Comment describing this milestone |  |
| AGENDAMARKERDATE | Date |  | I/E |  | Milestone date | 2014/10/23 |
| AGENDAMARKERTIME | Time |  | I/E |  | Milestone time | 11:00 |
| AGENDAMARKERDATETIME | Date-time |  | I |  | Milestone date/time | 2014/10/23 11:00 |
| DURATION | Duration |  | I/E |  | Duration | 02:00 |
| LINKEDID | Ref. |  | I/E | Appointment | Linked identifier (appointment) | APP01 |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| AGENDAMARKERTYPE | String |  | I/E |  | Milestone type (free user definition) |  |
| AGENDAMARKERENDDATE | Date |  | E |  | Milestone date | 2014/10/23 |
| AGENDAMARKERENDTIME | Time |  | E |  | Milestone time | 13:00 |
| AGENDAMARKERENDDATETIME | Date-time |  | E |  | Milestone date/time | 2014/10/23 13:00 |
| VEHICLEREGISTRATIONPLATE | String |  | I/E |  | Vehicle registration plate |  |
| VEHICLEODOMETERDISTANCE | Integer |  | I/E |  | Vehicle odometer (km) |  |
| FILLER1 … FILLER5 | Text |  | I/E |  | Free data field of type text (alphanumeric) (series of 5 fields) |  |
| QUANTITY1 … QUANTITY5 | Real |  | I/E |  | Free data field of type number (real) (series of 5 fields) | -100.50 |
| LOGICAL1 … LOGICAL5 | Boolean |  | I/E |  | Free data field of type yes/no (Boolean) 1/0 or O/N or true/false (series of 5 fields) | 1 |
| DATE1 … DATE5 | Date |  | I/E |  | Free data field of type Date (series of 5 fields) | 16/01/2012 |
| DATETIME1 … DATETIME5 | Date-time |  | I/E |  | Free data field of type Date/Time (same date as DATE1) (series of 5 fields) | 2012/01/16 08:00 |
| PHOTO | String |  | E |  | Path to the image |  |
| STATUS | String |  | I/E |  | *Description not provided in the model.* |  |

Previous: [Customers](exchange-model-customers.md)
Next: [Vehicles, equipment, materials, and stock](exchange-model-vehicles-equipment-materials-and-stock.md)

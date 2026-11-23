---
description: "Exchange model reference: entities and fields of the Calendars, unavailabilities, and on-call duties domain."
---

# Calendars, unavailabilities, and on-call duties

## Workday type (WorkdayType)

Definition of day templates. WARNING: the default template "STDWORKDAY" is the template that provides the default values used when fields are not present in the imported entity.

**Identifier:** WORKDAYTYPEID · **Required:** WORKDAYTYPEID, WORKDAYTYPENAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| WORKDAYTYPEID | ID | Yes | I/E |  | Identifier of the day template in the company's information system | MON\_MODELE\_DE\_LUNDI |
| WORKDAYTYPENAME | String | Yes | I/E |  | Identifier of the day template in the company's information system |  |
| DAYBEGINTIME | Time |  | I/E |  | Start time of the day (HH:MM) | 08:00 |
| DAYENDTIME | Time |  | I/E |  | End time of the day (HH:MM) | 18:00 |
| DAYBEGINLUNCHPERIOD | Time |  | I/E |  | Start time of the sliding lunch break (HH:MM) | 12:00 |
| DAYENDLUNCHPERIOD | Time |  | I/E |  | End time of the sliding lunch break (HH:MM) | 14:00 |
| DAYLUNCHDURATION | Time |  | I/E |  | Duration of the lunch break (in minutes) | 60 |
| DAYISWORKED | Boolean |  | I/E |  | Defines whether this day is considered a worked day (1: yes, 0: no) | 1 |
| DAYISHOTELNIGHT | Boolean |  | I/E |  | Defines whether an overnight stay can be placed in the evening (1: yes, 0: no) | 0 |
| DAYISLUNCHLOCATED | Boolean |  | I/E |  | Defines whether the lunch break is located at a known address (1: yes, 0: no) | 0 |
| WORKDAYINDEX | Integer |  | I/E |  | Index of the day in the week | 0: all, 1: Monday, 2: Tuesday, etc.; default: 0 |
| WEEKNUMBER | Integer |  | I/E |  | Index of the week in the year |  |
| AREAID | Ref. |  | I/E | Area | Region this day belongs to | REG\_001 |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1; default: 1 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| DESCRIPTION | String |  | I/E |  | Description of the workday type |  |
| WORKSITEID | Ref. |  | I/E | Worksite | Work site this day belongs to | WS001 |
| GROUPNAME | String |  | I/E |  | Group name |  |
| DEPRECATEDID | Ref. |  | I | WorkdayType | Used to replace one workday reference with another (when a key changes in the external reference data) | WD\_001 |
| DUTYIGNOREDATLUNCH | Boolean |  | I/E |  | Sets whether the duty is ignored at lunch break(1: yes, 0: no) | 1 |
| DAYISNIGHTWORK | Boolean |  | I/E |  | Defines whether this day is a night work day (1: yes, 0: no) | 0 |
| MORNINGBUSINESSLOCATIONID | Ref. |  | I/E | BusinessLocation | *Description not provided in the model.* | MLOC1 |
| EVENINGBUSINESSLOCATIONID | Ref. |  | I/E | BusinessLocation | *Description not provided in the model.* | ELOC1 |
| DEPOTBUSINESSLOCATIONID | Ref. |  | I/E | BusinessLocation | *Description not provided in the model.* | DEPOT1 |

<!-- REVIEW: the source gives the same description for WORKDAYTYPEID and WORKDAYTYPENAME (identifier of the day template); WORKDAYTYPENAME is probably the name. -->

## Workweek type (WorkWeekType)

Definition of the workweek type entity.

**Identifier:** WORKWEEKTYPEID · **Required:** WORKWEEKTYPEID, WORKWEEKTYPENAME, WORKDAYTYPES

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| WORKWEEKTYPEID | ID | Yes | I/E |  | Identifier of the workweek type | SPECIAL\_WEEK01 |
| WORKWEEKTYPENAME | String | Yes | I/E |  | Name of the workweek type |  |
| WORKDAYTYPES (synonym: WORKDAYTYPEIDS) | Ref. list | Yes | I/E | WorkdayType | External identifier of the day types | MY\_MONDAY\_TEMPLATE,MY\_TUESDAY\_TEMPLATE,etc. |
| AREAID | Ref. |  | I/E | Area | Region the workweek belongs to | REG\_001 |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1; default: 1 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| STARTDAY | Integer |  | I/E |  | Start day of the week | 0=ANY DAY,1=MONDAY,2=TUESDAY,3=WEDNESDAY,4=THURSDAY,5=FRIDAY,6=SATURDAY,… |
| DESCRIPTION | String |  | I/E |  | Description of the workweek type |  |
| WORKSITEID | Ref. |  | I/E | Worksite | Work site this workweek belongs to | WS001 |
| GROUPNAME | String |  | I/E |  | Group name |  |
| DEPRECATEDID | Ref. |  | I | WorkWeekType | Used to replace one workweek type reference with another (when a key changes in the external reference data) | WW001 |

## Field worker workday (ResourceWorkday)

Application of specific workday templates for a resource (outside the standard week).

**Identifier:** — · **Required:** RESOURCEID, WORKDAYTYPEID, STARTDATE, ENDDATE

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| RESOURCEID | Ref. | Yes | I/E | HumanResource | Resource identifier |  |
| WORKDAYTYPEID | Ref. | Yes | I/E | WorkdayType | Identifier of the workday type to apply on the date. If provided as null (or by using the code "<NO\_VALUE>"), the day description fields must be given | MY\_MONDAY\_TEMPLATE |
| STARTDATE (synonym: START\_DATE) | Date (start) | Yes | I/E |  | Start date of the period during which the standard workday applies |  |
| ENDDATE (synonym: END\_DATE) | Date (end) | Yes | I/E |  | End date of the period during which the standard workday applies |  |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |
| CYCLEUNITLENGTH | Integer |  | I |  | Occurrence frequency | 1 |
| CYCLEUNIT | String |  | I |  | Frequency unit | 1: day 2: week 3: month |
| PERIODUNITLENGTH | Integer |  | I |  | Duration of the event | 1 |
| PERIODUNIT | String |  | I |  | Duration unit | 1: day 2: week 3: month |
| CYCLEDURINGUNITLENGTH | Integer |  | I |  | Period during which the event occurs | 4 |
| CYCLEDURINGUNIT | String |  | I |  | Unit of the period | 1: day 2: week 3: month |
| WORKWEEKTYPEID | Ref. |  | E | WorkWeekType | Workweek type identifier |  |
| DAYBEGINTIME | Time |  | I/E |  | Start time of the day (HH:MM). Used only to modify a day when WORDKDAYTYPEID is not provided | 08:00 |
| DAYENDTIME | Time |  | I/E |  | End time of the day (HH:MM). Used only to modify a day when WORDKDAYTYPEID is not provided | 18:00 |
| DAYBEGINLUNCHPERIOD | Time |  | I/E |  | Start time of the movable lunch break (HH:MM). Used only to modify a day when WORDKDAYTYPEID is not provided | 12:00 |
| DAYENDLUNCHPERIOD | Time |  | I/E |  | End time of the movable lunch break (HH:MM). Used only to modify a day when WORDKDAYTYPEID is not provided | 14:00 |
| DAYLUNCHDURATION | Time |  | I/E |  | Duration of the lunch break (in minutes). Used only to modify a day when WORDKDAYTYPEID is not provided | 60 |
| DAYISWORKED | Boolean |  | I/E |  | Defines whether the day is considered a worked day (1: yes, 0: no). Used only to modify a day when WORDKDAYTYPEID is not provided | 1 |
| DAYISHOTELNIGHT | Boolean |  | I/E |  | Defines whether an overnight stay can be placed in the evening (1: yes, 0: no). Used only to modify a day when WORDKDAYTYPEID is not provided | 0 |
| DAYISLUNCHLOCATED | Boolean |  | I/E |  | Defines whether the lunch break is located at a known address (1: yes, 0: no). Used only to modify a day when WORDKDAYTYPEID is not provided | 0 |
| ABBREVIATION | String |  | I/E |  | Abbreviation. Used only to modify a day when WORDKDAYTYPEID is not provided |  |
| DESCRIPTION | String |  | I/E |  | Description of the workday type. Used only to modify a day when WORDKDAYTYPEID is not provided |  |
| DUTYIGNOREDATLUNCH | Boolean |  | I/E |  | Sets whether duty is ignored at lunch break (1: yes, 0: no). Used only to modify a day when WORKDAYTYPEID is not provided | 1 |
| DAYOFWEEK | Integer |  | E |  | Day code | 1-Monday 2-Tuesday etc. (1 to 7 / 0 for undefined days) |
| DAYISNIGHTWORK | Boolean |  | I/E |  | Defines whether this day is considered night work (1: yes, 0: no). Used only to modify a day when WORKDAYTYPEID is not provided. | 0 |
| MORNINGBUSINESSLOCATIONID | Ref. |  | E | BusinessLocation | *Description not provided in the model.* | DEPOT1 |
| EVENINGBUSINESSLOCATIONID | Ref. |  | E | BusinessLocation | *Description not provided in the model.* | DEPOT1 |
| DEPOTBUSINESSLOCATIONID | Ref. |  | E | BusinessLocation | *Description not provided in the model.* | DEPOT1 |

<!-- REVIEW: the source writes WORDKDAYTYPEID (typo for WORKDAYTYPEID) in several descriptions; kept as is. -->

## Field worker workweek (ResourceWorkWeek)

Use a template for a specific workweek of a field worker.

**Identifier:** — · **Required:** RESOURCEID, WORKWEEKTYPEID

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| RESOURCEID | Ref. | Yes | I | HumanResource | Resource identifier |  |
| WORKWEEKTYPEID | Ref. | Yes | I | WorkWeekType | Identifier of the standard workweek | SPECIAL\_WEEK01 |
| STARTDATE (synonym: START\_DATE) | Date (start) |  | I |  | Start date of validity of the standard workweek |  |
| ENDDATE (synonym: END\_DATE) | Date (end) |  | I |  | End date of the period during which the standard workday applies |  |
| ACTION | String |  | I |  | Action verb to delete the record (DELETE) |  |
| CYCLEUNITLENGTH | Integer |  | I |  | Occurrence frequency | 1 |
| CYCLEUNIT | String |  | I |  | Frequency unit | 1: day 2: week 3: month |
| PERIODUNITLENGTH | Integer |  | I |  | Duration of the event | 1 |
| PERIODUNIT | String |  | I |  | Duration unit | 1: day 2: week 3: month |
| CYCLEDURINGUNITLENGTH | Integer |  | I |  | Period during which the event occurs | 4 |
| CYCLEDURINGUNIT | String |  | I |  | Unit of the period | 1: day 2: week 3: month |

## Public holiday (PublicHoliday)

Public holiday (valid for all regions).

**Identifier:** HOLIDAYID · **Required:** HOLIDAYDATE, HOLIDAYNAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| HOLIDAYID | ID |  | I/E |  | Identifier of the public holiday in the company's information system | FERIE\_01012012 |
| HOLIDAYDATE | Date | Yes | I/E |  | Date of the public holiday | 01/01/2012 |
| HOLIDAYNAME | String | Yes | I/E |  | Name of the public holiday as it appears to the user | Jour de l'an 2012 |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |
| DESCRIPTION | String |  | I/E |  | Description of the public holiday |  |
| AREAID | Ref. |  | I/E | Area | Region this public holiday belongs to | REG\_001 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| WORKSITEID | Ref. |  | I/E | Worksite | Work site this day belongs to | WS001 |

## Unavailability type (UnavailabilityType)

Definition of unavailability types.

**Identifier:** UNAVAILABILITYTYPEID · **Required:** UNAVAILABILITYTYPEID, UNAVAILABILITYTYPENAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| UNAVAILABILITYTYPEID | ID | Yes | I/E |  | Identifier of the unavailability type |  |
| UNAVAILABILITYTYPENAME | String | Yes | I/E |  | Name of this unavailability type as it appears to the user |  |
| DESCRIPTION | String |  | I/E |  | Comment describing this unavailability type |  |
| ISWORKTIME | Boolean |  | I/E |  | Is this unavailability type considered worked time? (e.g. meeting) | 0 |
| ISMULTIRESOURCE | Boolean |  | I/E |  | Is this unavailability type multi-resource? (e.g. meeting) | 0 |
| DEFAULT\_LOCATION | Integer |  | I/E |  | Default location of this unavailability type (0: at a given address, 1: at home, 2: at the agency; 3: optional location) |  |
| DEFAULT\_DURATION | Duration |  | I/E |  | Default duration of the unavailability (in minutes) |  |
| MIN\_DURATION | Duration |  | I/E |  | Maximum duration of the unavailability (in minutes) |  |
| MAX\_DURATION | Duration |  | I/E |  | Maximum duration of the unavailability (in minutes) |  |
| AREAID | Ref. |  | I/E | Area | Region this vehicle belongs to | REG\_001 |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the unavailability type (0,"N",false) | 1; default: 1 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| ISREQUIREDVALIDATION | Boolean |  | I/E |  | Does this unavailability require validation? | 0; default: 0 |
| GROUPNAME | String |  | I/E |  | Group name |  |
| FILLER1 … FILLER5 | Text |  | I/E |  | Free text data field (alphanumeric) (series of 5 fields) |  |
| QUANTITY1 … QUANTITY5 | Real |  | I/E |  | Free numeric data field (real) (series of 5 fields) | -100.50 |
| LOGICAL1 … LOGICAL5 | Boolean |  | I/E |  | Free yes/no data field (boolean) 1/0 or O/N or true/false (series of 5 fields) | 1 |
| DATE1 … DATE5 | Date |  | I/E |  | Free Date data field (series of 5 fields) | 16/01/2012 |
| DATETIME1 … DATETIME5 | Date-time |  | I/E |  | Free Date/Time data field (same date as DATE1) (series of 5 fields) | 2012/01/16 08:00 |
| DEPRECATEDID | Ref. |  | I | UnavailabilityType | Used to replace one unavailability type reference with another (when a key changes in the external reference data) | UVT\_001 |
| USEDTORELOAD | Boolean |  | I/E |  | Does this unavailability type reload? | 0; default: 0 |
| ISLUNCHBREAKOVERLAPDETECTED | Boolean |  | I/E |  | *Description not provided in the model.* |  |
| ISIGNOREDBYOPTIMIZATIONBEFOREVALIDATION | Boolean |  | I/E |  | *Description not provided in the model.* |  |

<!-- REVIEW: the source describes MIN_DURATION as "Durée maximale" (maximum duration), the same as MAX_DURATION; kept as is. AREAID is described as "Région d'appartenance de ce véhicule" (region this vehicle belongs to); kept as is. -->

## Unavailability (Unavailability)

Declaration of a specific unavailability.

**Identifier:** UNAVAILABILITYID · **Required:** UNAVAILABILITYID, RESOURCEID, UNAVAILABILITY\_TYPEID

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| UNAVAILABILITYID | ID | Yes | I/E |  | Identifier of the unavailability |  |
| DATEBEGIN | Date (start) |  | I/E |  | Start date of the unavailability (DD/MM/YYYY) | 25/12/2012 |
| DATEEND | Date (end) |  | I/E |  | End date of the unavailability (DD/MM/YYYY) | 25/12/2012 |
| TIMEBEGIN | Time |  | I/E |  | Start time of the unavailability (HH:MM) | 00:00 |
| TIMEEND | Time |  | I/E |  | End time of the unavailability (HH:MM) | 23:59 |
| RESOURCEID | Ref. | Yes | I/E | HumanResource | Name of the field worker who is not available | TECH\_001 |
| UNAVAILABILITY\_TYPEID (synonym: UNAVAILABILITY\_TYPE) | Ref. | Yes | I/E | UnavailabilityType | Type of the unavailability |  |
| ADDRESS | Address |  | I/E |  | Postal address of the unavailability (street + street number) | 66 avenue du Maine |
| CITY | Address |  | I/E |  | City of the unavailability address | PARIS |
| CODEZONE | Address |  | I/E |  | Postcode of the unavailability | 75014 |
| ADDRESSINFO | Address |  | I/E |  | Additional address information for the unavailability | 3ème étage, porte droite |
| COUNTRY | Address |  | I/E |  | ISO country code | FR, UK, DE, SP, CH etc |
| X | X coord. |  | I/E |  | X coordinate of the unavailability (from geocoding and projected on a map) | 258470.17 |
| Y | Y coord. |  | I/E |  | Y coordinate of the unavailability (from geocoding and projected on a map) | 6247669.8 |
| XGEO | Longitude |  | I/E |  | Geographic longitude of the unavailability (GPS position) | 2.32168 |
| YGEO | Latitude |  | I/E |  | Geographic latitude of the unavailability (GPS position) | 48.83928 |
| PERIODICITY\_LENGTH | Integer |  | I/E |  | Length of the periodicity |  |
| PERIODICITY\_UNIT | Integer |  | I/E |  | Unit of the periodicity (1: day, 2: week, 3: month) |  |
| PERIODICITY\_DATEBEGIN | Date (start) |  | I/E |  | The periodicity start date and the unavailability start date must be the same | 2012/12/25 |
| PERIODICITY\_DATEEND | Date (end) |  | I/E |  | End date of the periodicity | 01/01/2012 |
| COMMENT (synonym: DESCRIPTION) | String |  | I/E |  | Comment about this unavailability |  |
| XYNMEA | NMEA coord. |  | E |  | Geographic long/lat position of the exceptional location (NMEA sentence used by some GPS devices) |  |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1; default: 1 |
| GEOCODING\_TYPE | Geocoding |  | E |  | Geocoding type of the address (1: town level, 2: street level, 3: approximate street number, 4: exact street number, 5: geo-positioned) | 4 |
| GEOCODING\_SCORE | Geocoding |  | E |  | Geocoding score of the address between 0.0 and 1.0 | 0.855 |
| BUILDING | Address |  | I/E |  | Building name | Bat. A |
| INITIALINPUT | Address |  | E |  | Initial address (address + postcode + city) | 66 avenue du Maine 75014 PARIS |
| DISTRICT | Address |  | I/E |  | Department |  |
| DATETIMEBEGIN | Date-time |  | I/E |  | Start date and time of the unavailability (DD/MM/YYYY HH:MM) | 25/12/2012 08:00 |
| DATETIMEEND | Date-time |  | I/E |  | End date and time of the unavailability (DD/MM/YYYY HH:MM) | 25/12/2012 20:00 |
| TIMEEXTENT | String |  | I |  | Type of daily unavailability time ranges (can be a custom range such as "8:00-18:00", or predefined types: <br/>DAY(1) From the end of the morning rest -> start of the evening rest (uses the resource's work schedule)<br/>MORNING(2) From the end of the morning rest -> start of the lunch rest (uses the resource's work schedule)<br/>AFTERNOON(3),EVENING(3) From the end of the lunch rest -> start of the evening rest (uses the resource's work schedule)<br/>MORNING\_EVENING(4) Creates 2 time ranges (Morning + Evening) (uses the resource's work schedule)<br>/FULLDAY(5),D(5) From 00:00 -> 23:59 <br/>FULLMORNING(6),AM(6) From 00:00 -> 12:00<br/>FULLEVENING(7),PM(7) From 12:00 -> 23:59 <br/>MULTIDAYS(8) creates a single date range from the end of the first morning's break to the start of the last evening's break (uses the resource's work schedule) | 1 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| STATUS | Integer |  | I/E |  | Status | { 0=UNKNOWN ,10 = CANCELED,21 = REQUESTED, 29=ACCEPTED; |
| ACTION | String |  | I |  | Action verb to delete the record (DELETE) |  |
| FILLER1 … FILLER5 | Text |  | I/E |  | Free text data field (alphanumeric) (series of 5 fields) |  |
| QUANTITY1 … QUANTITY5 | Real |  | I/E |  | Free numeric data field (real) (series of 5 fields) | -100.50 |
| LOGICAL1 … LOGICAL5 | Boolean |  | I/E |  | Free yes/no data field (boolean) 1/0 or O/N or true/false (series of 5 fields) | 1 |
| DATE1 … DATE5 | Date |  | I/E |  | Free Date data field (series of 5 fields) | 16/01/2012 |
| DATETIME1 … DATETIME5 | Date-time |  | I/E |  | Free Date/Time data field (same date as DATE1) (series of 5 fields) | 2012/01/16 08:00 |
| DEPRECATEDID | Ref. |  | I | Unavailability | Used to replace one unavailability reference with another (when a key changes in the external reference data) | UV\_001 |
| SECTORID | Ref. |  | I | Sector | Sector identifier (used when the default location of this unavailability type is 4 (4: at the center of the sector) | SEC\_001 |

<!-- REVIEW: the STATUS example in the source is an unclosed brace ("{ 0=INCONNUE ,10 = ANNULÉE,21 = DEMANDÉE, 29=ACCEPTÉE;"); status labels translated, punctuation kept. The SECTORID description has an unclosed parenthesis in the source. -->

## Express unavailability (ExpressUnavailability)

Express unavailability.

**Identifier:** EXPRESSUNAVAILABILITYID · **Required:** EXPRESSUNAVAILABILITYID, RESOURCEID

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| EXPRESSUNAVAILABILITYID | ID | Yes | I |  | Identifier of the express unavailability | EUAV01 |
| RESOURCEID | Ref. | Yes | I | HumanResource | Resource identifier | RES01 |
| DATE | Date |  | I |  | Date of the unavailability | 22/03/2018 |
| TIME | Time |  | I |  | Start time of the unavailability | 11:00 |
| DATETIME | Date-time |  | I |  | End time of the unavailability | 22/03/2018 13:30 |
| TIMEEXTENT | Boolean |  | I |  | To create a morning/evening unavailability (MORNING/EVENING) if the duration is not provided | MORNING/EVENING |
| ACTION | Boolean |  | I |  | Action verb to delete the record (DELETE) |  |
| ACTIVE | Boolean |  | I |  | Activation (1,"O",true) / Deactivation of the unavailability (0,"N",false) | 1; default: 1 |

<!-- REVIEW: in the source, DATETIME is described as the end time of the unavailability while TIME is the start time; TIMEEXTENT and ACTION are typed Boolean although they take text values. Kept as is. -->

## Exceptional location type (ExceptLocationType)

Definition of the exceptlocation-type entity.

**Identifier:** EXCEPTLOCATIONTYPEID · **Required:** EXCEPTLOCATIONTYPEID, EXCEPTLOCATIONTYPENAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| EXCEPTLOCATIONTYPEID | ID | Yes | I/E |  | Identifier of the exceptlocation type | ELT001 |
| EXCEPTLOCATIONTYPENAME | String | Yes | I/E |  | Name of the exceptlocation type |  |
| DESCRIPTION | String |  | I/E |  | Description |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| ALLOWOVERRUN | String |  | I/E |  | Allow overruns |  |
| DAYUSEDMODEL | String |  | I/E |  | Day template used |  |
| WORKBEGINTIME | String |  | I/E |  | Start time |  |
| WORKENDTIME | String |  | I/E |  | End time |  |
| ADDRESS | String |  | I/E |  | Postal address of the exceptional location (street + street number) | 66 avenue du Maine |
| CITY | String |  | I/E |  | City of the exceptional location address | PARIS |
| CODEZONE | String |  | I/E |  | Postcode of the exceptional location | 75014 |
| ADDRESSINFO | String |  | I/E |  | Additional address information for the exceptional location | 3ème étage, porte droite |
| COUNTRY | String |  | I/E |  | ISO country code | FR, UK, DE, SP, CH etc. |
| X | String |  | I/E |  | X coordinate of the exceptional location (from geocoding and projected on a map) | 258470.17 |
| Y | String |  | I/E |  | Y coordinate of the exceptional location (from geocoding and projected on a map) | 6247669.8 |
| XGEO | String |  | I/E |  | Geographic longitude of the exceptional location (GPS position) | 2.32168 |
| YGEO | String |  | I/E |  | Geographic latitude of the exceptional location (GPS position) | 48.83928 |
| XYNMEA | String |  | I/E |  | Geographic long/lat position of the exceptional location (NMEA sentence used by some GPS devices) |  |
| GEOCODING\_TYPE | String |  | I/E |  | Geocoding type of the address (1: town level, 2: street level, 3: approximate street number, 4: exact street number, 5: geo-positioned) | 4 |
| GEOCODING\_SCORE | String |  | I/E |  | Geocoding score of the address between 0.0 and 1.0 | 0,855 |
| BUILDING | String |  | I/E |  | Building name | Bat. A |
| INITIALINPUT | String |  | I/E |  | Initial address (address + postcode + city) | 66 avenue du Maine 75014 PARIS |
| DISTRICT | String |  | I/E |  | Department |  |
| AREAID | Ref. |  | I/E | Area | Region the exceptlocation type belongs to | REG\_001 |
| ACTIVE | String |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1; default: 1 |
| PERIODICITYTYPEID | Ref. |  | I/E | PeriodicityType | Identifier of the periodicity type |  |
| BUSINESSLOCATIONID | Ref. |  | I/E | BusinessLocation | Identifier of the establishment location |  |
| FILLER1 … FILLER5 | Text |  | I/E |  | Free text data field (alphanumeric) (series of 5 fields) |  |
| QUANTITY1 … QUANTITY5 | Real |  | I/E |  | Free numeric data field (real) (series of 5 fields) | -100.50 |
| LOGICAL1 … LOGICAL5 | Boolean |  | I/E |  | Free yes/no data field (boolean) 1/0 or O/N or true/false (series of 5 fields) | 1 |
| DEPRECATEDID | Ref. |  | I | ExceptLocationType | Used to replace one exceptional location reference with another (when a key changes in the external reference data) | WS\_001 |
| MAXOVERRUNMORNINGOVERNIGHT | Duration |  | I/E |  | Maximum morning overrun to justify an overnight stay | 00:45 |
| MAXOVERRUNEVENINGOVERNIGHT | Duration |  | I/E |  | Maximum evening overrun to justify an overnight stay | 00:45 |

## Exceptional location (ExceptLocation)

Definition of exceptional locations (exceptional place and/or time). This is a period during which the field worker does not leave from or return to their standard address, or does not leave or return at their standard hours. It is used for hotel nights.

**Identifier:** EXCEPTLOCATIONID · **Required:** EXCEPTLOCATIONID, RESOURCEID, DATEBEGIN, DATEEND

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| EXCEPTLOCATIONID (synonym: EXCEPTLOCATION\_ID) | ID | Yes | I/E |  | Identifier of the exceptional location (exceptional place and/or time) |  |
| RESOURCEID | Ref. | Yes | I/E | HumanResource | Identifier of the resource to which this exceptional location (exceptional place and/or time) is assigned |  |
| ADDRESS | Address |  | I/E |  | Postal address of the exceptional location (street + street number) | 66 avenue du Maine |
| CITY | Address |  | I/E |  | City of the exceptional location address | PARIS |
| CODEZONE | Address |  | I/E |  | Postcode of the exceptional location | 75014 |
| ADDRESSINFO | Address |  | I/E |  | Additional address information for the exceptional location | 3ème étage, porte droite |
| COUNTRY | Address |  | I/E |  | ISO country code | FR, UK, DE, SP, CH etc |
| X | X coord. |  | I/E |  | X coordinate of the exceptional location (from geocoding and projected on a map) | 258470.17 |
| Y | Y coord. |  | I/E |  | Y coordinate of the exceptional location (from geocoding and projected on a map) | 6247669.8 |
| XGEO | Longitude |  | I/E |  | Geographic longitude of the exceptional location (GPS position) | 2.32168 |
| YGEO | Latitude |  | I/E |  | Geographic latitude of the exceptional location (GPS position) | 48.83928 |
| DATEBEGIN | Date (start) | Yes | I/E |  | Start date of the period during which this exceptional location applies (DD/MM/YYYY) |  |
| DATEEND | Date (end) | Yes | I/E |  | End date of the period during which this exceptional location applies (DD/MM/YYYY) |  |
| STARTS\_MORNING | Boolean |  | I/E |  | To declare if the exceptional location starts in the morning (for example 00:00 am to 08:00 am) | 0 |
| ENDS\_EVENING | Boolean |  | I/E |  | To declare if the exceptional location starts in the evening (for example 08:00 pm to 00:00 pm) | 1 |
| TIMEBEGIN | Time |  | I/E |  | Exceptional time at which to start the workday when the field worker is at an exceptional location (hotel) | HH:MM |
| TIMEEND | Time |  | I/E |  | Exceptional time at which to end the workday when the field worker is at an exceptional location (hotel) | HH:MM |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1; default: 1 |
| XYNMEA | NMEA coord. |  | E |  | Geographic long/lat position of the exceptional location (NMEA sentence used by some GPS devices) |  |
| GEOCODING\_TYPE | Geocoding |  | E |  | Geocoding type of the address (1: town level, 2: street level, 3: approximate street number, 4: exact street number, 5: geo-positioned) | 4 |
| GEOCODING\_SCORE | Geocoding |  | E |  | Geocoding score of the address between 0.0 and 1.0 | 0.855 |
| DESCRIPTION | String |  | I/E |  | Comment describing this exceptional location |  |
| BUILDING | Address |  | I/E |  | Building name | Bat. A |
| INITIALINPUT | Address |  | E |  | Initial address (address + postcode + city) | 66 avenue du Maine 75014 PARIS |
| DISTRICT | Address |  | I/E |  | Department |  |
| STATUS | String |  | I/E |  | Indication of the location status (0 - Unknown, 1 - To be confirmed, 2 - Confirmed) | 1; default: 1 (To be confirmed) |
| ACTION | String |  | I/E |  | Action verb to force a specific import behavior (DELETE) to remove exceptional locations | DELETE |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| EXCEPTLOCATIONTYPE | Ref. |  | I/E | ExceptLocationType | Identifier of the exceptional location type | ELT001 |
| MAXOVERRUNMORNINGOVERNIGHT | Duration |  | I/E |  | Maximum morning overrun to justify an overnight stay | 00:45 |
| MAXOVERRUNEVENINGOVERNIGHT | Duration |  | I/E |  | Maximum evening overrun to justify an overnight stay | 00:45 |

<!-- REVIEW: the source describes ENDS_EVENING as "if the exceptional location starts in the evening"; kept as is. -->

## Locked day (AgendaControlledDate)

Definition of the locked day.

**Identifier:** AGENDACONTROLLEDDATEID · **Required:** AGENDACONTROLLEDDATEID, RESOURCEID

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| AGENDACONTROLLEDDATEID | ID | Yes | I/E |  | Identifier of the locked day | HR1-20141023-BD etc. |
| RESOURCEID | Ref. | Yes | I/E | HumanResource | Definition of the resource of the locked day |  |
| CAUSE | String |  | I/E |  | Cause of the locked day |  |
| CAUSECODE | Integer |  | I/E |  | Cause code of the locked day |  |
| STARTDATE | Date |  | I/E |  | Start date of the locked day | 2014/10/23 |
| ENDDATE | Date |  | I/E |  | End date of the locked day | 2014/10/23 |
| DESCRIPTION | String |  | I/E |  | Comment describing this locked day |  |
| STATUS | String |  | I/E |  | Status of the locked day DayStatus {(0, DISABLED),(1,CLOSED),(2,SEALED),(4,FORCED),(5,REQUESTED),(6,VALIDATED),(7,REFUSED)} |  |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |
| ENTRYHRID | Ref. |  | I/E | HumanResource | Identifier of the resource that created this locked day | 1 |
| VALIDATIONHRID | Ref. |  | I/E | HumanResource | Identifier of the resource that confirmed this locked day |  |
| ENTRYTIME | Time |  | I/E |  | Time the appointment was created in Nomadia Field Service (or import date) | 11:00 |
| VALIDATIONTIME | Time |  | I/E |  | Time the locked day was confirmed | 12:00 |
| ENTRYDATETIME | Time |  | I/E |  | Date and time the appointment was created in Nomadia Field Service (or import date) | 2012/01/01 10:00 |
| VALIDATIONDATETIME | Time |  | I/E |  | Date and time the appointment was confirmed | 2012/01/01 10:00 |
| ENTRYDATE | Date |  | I/E |  | Date the locked day was created in Nomadia Field Service (or import date) | 01/01/2012 |
| VALIDATIONDATE | Date |  | I/E |  | Date the locked day was created | 01/01/2012 |

## On-call duty type (DutyType)

Definition of the on-call duty type.

**Identifier:** DUTYTYPEID · **Required:** DUTYTYPEID, DUTYTYPENAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| DUTYTYPEID | ID | Yes | I/E |  | Identifier of the on-call duty type | DT001 |
| DUTYTYPENAME | String | Yes | I/E |  | Name of the type |  |
| FUNCTIONID (synonym: RESOURCETYPEID) | Ref. |  | I/E | ResourceType | Identifier of the job type | RES001 |
| WORKSITEID | Ref. |  | I/E | Worksite | Work site identifier | WS001 |
| AREAID | Ref. |  | I/E | Area | Region identifier | REG\_001 |
| LEVEL | String |  | I/E |  | Level |  |
| DESCRIPTION | String |  | I/E |  | Description |  |
| APPLYMORNING | Boolean |  | I/E |  | Works in the morning | 1/0 or O/N or true/false |
| APPLYEVENING | Boolean |  | I/E |  | Works in the evening | 1/0 or O/N or true/false |
| APPLYLUNCH | Boolean |  | I/E |  | Works at midday | 1/0 or O/N or true/false |
| TIMEENDLUNCH | Time |  | I/E |  | End of the meal break | 13:30 |
| TIMESTARTLUNCH | Time |  | I/E |  | Start of the meal break | 12:30 |
| TIMESTARTMORNING | Time |  | I/E |  | Morning start time | 02:00 |
| TIMEENDMORNING | Time |  | I/E |  | Morning end time | 08:00 |
| TIMESTARTEVENING | Time |  | I/E |  | Evening start time | 19:00 |
| TIMEENDEVENING | Time |  | I/E |  | Evening end time | 23:00 |
| LOCATIONUSAGE | String |  | I/E |  | Location |  |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1; default: 1 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| GROUPNAME | String |  | I/E |  | Group name |  |
| DEPRECATEDID | Ref. |  | I | DutyType | Used to replace one on-call duty type reference with another (when a key changes in the external reference data) | DT\_001 |

## On-call week type (DutyWeekType)

Definition of the on-call week type.

**Identifier:** DUTYWEEKTYPEID · **Required:** DUTYWEEKTYPEID, DUTYWEEKTYPENAME, DUTYDAYTYPES

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| DUTYWEEKTYPEID | ID | Yes | I/E |  | Identifier of the on-call week type | DWT001 |
| DUTYWEEKTYPENAME | String | Yes | I/E |  | Name of the type |  |
| DUTYDAYTYPES (synonym: DUTYDAYTYPEIDS) | Ref. list | Yes | I/E | DutyType | List of on-call duty type IDs |  |
| AREAID | Ref. |  | I/E | Area | Region identifier | REG\_001 |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1; default: 1 |
| WORKSITEID | Ref. |  | I/E | Worksite | Work site identifier | WS001 |
| DESCRIPTION | String |  | I/E |  | Description |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| STARTDAY | Integer |  | I/E |  | Start day of the week | 0=ANY DAY,1=MONDAY,2=TUESDAY,3=WEDNESDAY,4=THURSDAY,5=FRIDAY,6=SATURDAY,… |
| GROUPNAME | String |  | I/E |  | Group name |  |
| DEPRECATEDID | Ref. |  | I | DutyWeekType | Used to replace one on-call week reference with another (when a key changes in the external reference data) | DW\_001 |
| TRANSFERMOMENT | String |  | I/E |  | Phase at which the on-call duty starts | UNDEFINED,MORNING,LUNCH,EVENING,PRECISE\_TIME |
| TRANSFERMOMENTTIME | Time |  | I/E |  | Time at which the on-call duty starts | 08:00 |
| WEEKTEMPLATETYPE | Ref. |  | I/E | WorkWeekType | *Description not provided in the model.* | STD |

## On-call duty (Duty)

Definition of the on-call duty.

**Identifier:** DUTYID · **Required:** DUTYID, DUTYTYPEID, RESOURCEID, DATEBEGIN, DATEEND

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| DUTYID | ID | Yes | I/E |  | Identifier of the on-call duty | DT001 |
| DUTYNAME | String |  | I/E |  | Name of the type |  |
| DUTYTYPEID | Ref. | Yes | I/E | DutyType | Type identifier | DT001 |
| FUNCTIONID (synonym: RESOURCETYPEID) | Ref. |  | I/E | ResourceType | Identifier of the job type | RES001 |
| RESOURCEID | Ref. | Yes | I/E | HumanResource | Field worker identifier | HR001 |
| WORKSITEID | Ref. |  | I/E | Worksite | Work site identifier | WS001 |
| LEVEL | String |  | I/E |  | Level |  |
| DESCRIPTION | String |  | I/E |  | Description |  |
| APPLYMORNING | Boolean |  | I/E |  | Works in the morning | 1/0 or O/N or true/false |
| APPLYEVENING | Boolean |  | I/E |  | Works in the evening | 1/0 or O/N or true/false |
| APPLYLUNCH | Boolean |  | I/E |  | Works at midday | 1/0 or O/N or true/false |
| TIMEENDLUNCH | Time |  | I/E |  | End of the meal break | 13:30 |
| TIMESTARTLUNCH | Time |  | I/E |  | Start of the meal break | 12:30 |
| TIMESTARTMORNING | Time |  | I/E |  | Morning start time | 08:00 |
| TIMEENDMORNING | Time |  | I/E |  | Morning end time | 12:30 |
| TIMESTARTEVENING | Time |  | I/E |  | Evening start time | 02:00 |
| TIMEENDEVENING | Time |  | I/E |  | Evening end time | 18:00 |
| STATUS | String |  | I/E |  | Status of the on-call duty |  |
| DATEBEGIN | Date (start) | Yes | I/E |  | Start date | 2015/09/01 |
| DATEEND | Date (end) | Yes | I/E |  | End date | 2015/12/01 |
| MISSIONID | String |  | I/E |  | Mission identifier |  |
| LOCATIONUSAGE | String |  | I/E |  | Location |  |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |
| FILLER1 … FILLER5 | Text |  | I/E |  | Free text data field (alphanumeric) (series of 5 fields) |  |
| LOGICAL1 … LOGICAL5 | Boolean |  | I/E |  | Free yes/no data field (boolean) 1/0 or O/N or true/false (series of 5 fields) | 1 |
| QUANTITY1 … QUANTITY5 | Real |  | I/E |  | Free numeric data field (real) (series of 5 fields) | -100.50 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| DUTYWEEKTYPEID | Ref. |  | E | DutyWeekType | Identifier of the on-call week type |  |
| DUTYWEEKTYPEBEGINDATE | Date (start) |  | E |  | Start date of the period during which the standard week used to create this on-call day applies. Empty if dutyweektypeid is undefined. |  |
| DUTYWEEKTYPEENDDATE | Date (end) |  | E |  | End date of the period during which the standard week used to create this on-call day applies. Empty if dutyweektypeid is undefined. |  |
| DUTYREPLACEMENTRESOURCEID | Ref. |  | E | HumanResource | Identifier of the field worker replacing the on-call duty | RES001 |
| DUTYREPLACEMENTBEGINDATETIME | Date (start) |  | E |  | Start date and time of the period during which the on-call replacement applies |  |
| DUTYREPLACEMENTENDDATETIME | Date (end) |  | E |  | End date and time of the period during which the on-call replacement applies |  |
| DUTYREPLACEMENTBEGINDATE | Date (start) |  | E |  | Start date of the period during which the on-call replacement applies |  |
| DUTYREPLACEMENTENDDATE | Date (end) |  | E |  | End date of the period during which the on-call replacement applies |  |
| DUTYREPLACEMENTBEGINTIME | Time |  | E |  | Start time of the period during which the on-call replacement applies |  |
| DUTYREPLACEMENTENDTIME | Time |  | E |  | End time of the period during which the on-call replacement applies |  |
| DUTYREPLACEMENTDESCRIPTION | String |  | E |  | Description of the on-call replacement |  |

## On-call week (DutyWeek)

Definition of the on-call duty from the week type.

**Identifier:** — · **Required:** RESOURCEID, DUTYWEEKTYPEID, DATEBEGIN, DATEEND

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| RESOURCEID | Ref. | Yes | I | HumanResource | Field worker identifier | HR001 |
| DUTYWEEKTYPEID | Ref. | Yes | I | DutyWeekType | Identifier of the on-call week type | DWT001 |
| DATEBEGIN | Date (start) | Yes | I |  | Start date | 2015/09/01 |
| DATEEND | Date (end) | Yes | I |  | End date | 2015/12/01 |
| LEVEL | Integer |  | I |  | Level |  |
| ACTION | String |  | I |  | Action verb to delete the record (DELETE) |  |

## On-call replacement (DutyReplacement)

Definition of the on-call replacement.

**Identifier:** DUTYREPLACEMENTID · **Required:** STARTDATETIME, ENDDATETIME, MAINREPLACEMENTEXTREF, REPLACEMENTHRID

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| DUTYREPLACEMENTID | ID |  | I/E |  | Identifier of the on-call replacement | DR001 |
| STARTDATETIME | Date (start) | Yes | I/E |  | Start date | 10/11/2021 |
| ENDDATETIME | Date (end) | Yes | I/E |  | End date | 12/11/2021 |
| DESCRIPTION | String |  | I/E |  | Description |  |
| MAINREPLACEMENTEXTREF | String | Yes | I/E |  | Replacement external reference | DRT001 |
| DUTYID | Ref. |  | I/E | Duty | On-call duty identifier | D001 |
| REPLACEMENTHRID | Ref. | Yes | I/E | HumanResource | Identifier of the replacement resource | HR001 |
| REPLACEDHRID | Ref. |  | I/E | HumanResource | Identifier of the replaced resource | HR\_001 |
| ACTION | String |  | I/E |  | Action verb to delete the record | DELETE |

## Establishment location (BusinessLocation)

Definition of establishments (hotels).

**Identifier:** BUSINESSLOCATIONID · **Required:** BUSINESSLOCATIONID, DATEBEGIN

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| BUSINESSLOCATIONID | ID | Yes | I/E |  | Identifier of the establishment (hotel) | HOT\_001 |
| BUSINESSLOCATIONNAME | String |  | I/E |  | Name of the establishment (hotel) as it appears to the user |  |
| DESCRIPTION | String |  | I/E |  | Comment describing this establishment (hotel) |  |
| ADDRESS | Address |  | I/E |  | Postal address of the establishment (hotel) (street + street number) | 66 avenue du Maine |
| CITY | Address |  | I/E |  | City of the establishment (hotel) address | PARIS |
| CODEZONE | Address |  | I/E |  | Postcode of the establishment (hotel) | 75014 |
| ADDRESSINFO | Address |  | I/E |  | Additional address information for the establishment (hotel) | 3ème étage, porte droite |
| COUNTRY | Address |  | I/E |  | ISO country code | FR, UK, DE, SP, CH etc |
| X | X coord. |  | I/E |  | X coordinate of the establishment (hotel) (from geocoding and projected on a map) | 258470.17 |
| Y | Y coord. |  | I/E |  | Y coordinate of the establishment (hotel) (from geocoding and projected on a map) | 6247669.8 |
| XGEO | Longitude |  | I/E |  | Geographic longitude of the establishment (hotel) (GPS position) | 2.32168 |
| YGEO | Latitude |  | I/E |  | Geographic latitude of the establishment (hotel) (GPS position) | 48.83928 |
| DATEBEGIN | Date (start) | Yes | I/E |  | Start (opening) date of this establishment (hotel) | 01/01/2012 |
| DATEEND | Date (end) |  | I/E |  | End (closing) date of this establishment (hotel) | 01/01/2012 |
| XYNMEA | NMEA coord. |  | E |  | Geographic long/lat position of the establishment (hotel) (NMEA sentence used by some GPS devices) |  |
| GEOCODING\_TYPE | Geocoding |  | E |  | Geocoding type of the address (1: town level, 2: street level, 3: approximate street number, 4: exact street number, 5: geo-positioned) | 4 |
| GEOCODING\_SCORE | Geocoding |  | E |  | Geocoding score of the address between 0.0 and 1.0 | 0.855 |
| ADDR\_CHECKED | Integer |  | I |  | Has the position been validated? (0: no, 1: yes) | 0; default: 0 |
| BUILDING | Address |  | I/E |  | Building name | Bat. A |
| INITIALINPUT | Address |  | E |  | Initial address (address + postcode + city) | 66 avenue du Maine 75014 PARIS |
| DISTRICT | Address |  | I/E |  | Department |  |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| CONTACTLASTNAME | String |  | I/E |  | Name of the main contact of the manager of this hotel / site |  |
| CONTACTFIRSTNAME | String |  | I/E |  | Name of the main contact of the manager of this hotel / site |  |
| CONTACTCELLULARPHONE | String |  | I/E |  | Mobile number to reach the main contact of this hotel / site |  |
| CONTACTWORKPHONE | String |  | I/E |  | Landline number to reach the main contact of this hotel / site on site |  |
| CONTACTWORKEMAIL | String |  | I/E |  | Email address to reach the main contact of this hotel / site |  |
| DAY1 … DAY7 | String |  | I/E |  | (series of 28 fields) |  |
| DAYBEGINTIME | Time |  | I |  | Default opening time of this hotel for all days of the week (HH:MM / 00:00 if closed) | 09:00 |
| DAYENDTIME | Time |  | I |  | Default closing time of this hotel for all days of the week (HH:MM / 00:00 if closed) | 18:30 |
| DAYBEGINLUNCHPERIOD | Time |  | I |  | Default midday closing time of this hotel for all days of the week (HH:MM / 00:00 if closed) | 13:00 |
| DAYENDLUNCHPERIOD | Time |  | I |  | Default afternoon reopening time of this hotel for all days of the week (HH:MM / 00:00 if closed) | 14:00 |
| CLOSINGID | ID |  | I |  | Identifier of the closing period | CLOSED\_CLI\_001\_01082012\_15082112 |
| CLOSINGSTARTDATE | Date (start) |  | I |  | Start date of the closing period | 01/08/2012 |
| CLOSINGENDDATE | Date (end) |  | I |  | End date of the closing period | 15/08/2012 |
| CLOSINGDESCRIPTION | String |  | I |  | Description of the closing period |  |
| CLOSINGTIMEBEGIN | Time |  | I |  | Start time of the closing period | 08:00 |
| CLOSINGTIMEEND | Time |  | I |  | End time of the closing period | 18:00 |
| GROUPNAME | String |  | I/E |  | Group name |  |
| FILLER1 … FILLER5 | Text |  | I/E |  | Free text data field (alphanumeric) (series of 5 fields) |  |
| QUANTITY1 … QUANTITY5 | Real |  | I/E |  | Free numeric data field (real) (series of 5 fields) | -100.50 |
| LOGICAL1 … LOGICAL5 | Boolean |  | I/E |  | Free yes/no data field (boolean) 1/0 or O/N or true/false (series of 5 fields) | 1 |
| DATE1 … DATE5 | Date |  | I/E |  | Free Date data field (series of 5 fields) | 16/01/2012 |
| DATETIME1 … DATETIME5 | Date-time |  | I/E |  | Free Date/Time data field (same date as DATE1) (series of 5 fields) | 2012/01/16 08:00 |
| AREAID | Ref. |  | I/E | Area | *Description not provided in the model.* | REG\_001 |
| WORKSITEID | Ref. |  | I/E | Worksite | *Description not provided in the model.* | WS001 |

<!-- REVIEW: the source describes CONTACTFIRSTNAME with the same text as CONTACTLASTNAME ("Nom du contact principal"); kept as is. -->

## Depot (DepotBusinessLocation)

Definition of depot.

**Identifier:** DEPOTLOCATIONID · **Required:** DEPOTLOCATIONID, DATEBEGIN

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| DEPOTLOCATIONID | ID | Yes | I/E |  | *Description not provided in the model.* |  |
| DEPOTLOCATIONNAME | String |  | I/E |  | *Description not provided in the model.* |  |
| DESCRIPTION | String |  | I/E |  | *Description not provided in the model.* |  |
| ADDRESS | Address |  | I/E |  | *Description not provided in the model.* | 66 avenue du Maine |
| CITY | Address |  | I/E |  | *Description not provided in the model.* | PARIS |
| CODEZONE | Address |  | I/E |  | *Description not provided in the model.* | 75014 |
| ADDRESSINFO | Address |  | I/E |  | *Description not provided in the model.* | 3rd floor, right door |
| COUNTRY | Address |  | I/E |  | *Description not provided in the model.* | FR, UK, DE, SP, CH etc. |
| X | X coord. |  | I/E |  | *Description not provided in the model.* | 258470.17 |
| Y | Y coord. |  | I/E |  | *Description not provided in the model.* | 6247669.8 |
| XGEO | Longitude |  | I/E |  | *Description not provided in the model.* | 2.32168 |
| YGEO | Latitude |  | I/E |  | *Description not provided in the model.* | 48.83928 |
| DATEBEGIN | Date (start) | Yes | I/E |  | *Description not provided in the model.* | 2012/01/01 |
| DATEEND | Date (end) |  | I/E |  | *Description not provided in the model.* | 2012/01/01 |
| XYNMEA | NMEA coord. |  | E |  | *Description not provided in the model.* |  |
| GEOCODING\_TYPE | Geocoding |  | E |  | *Description not provided in the model.* | 4 |
| GEOCODING\_SCORE | Geocoding |  | E |  | *Description not provided in the model.* | 0,855 |
| ADDR\_CHECKED | Integer |  | I |  | *Description not provided in the model.* | 0; default: 0 |
| BUILDING | Address |  | I/E |  | *Description not provided in the model.* | BLOCK A |
| INITIALINPUT | Address |  | E |  | *Description not provided in the model.* | 66 avenue du Maine 75014 PARIS |
| DISTRICT | Address |  | I/E |  | *Description not provided in the model.* |  |
| ACTION | String |  | I/E |  | *Description not provided in the model.* |  |
| ABBREVIATION | String |  | I/E |  | *Description not provided in the model.* |  |
| CONTACTLASTNAME | String |  | I/E |  | *Description not provided in the model.* |  |
| CONTACTFIRSTNAME | String |  | I/E |  | *Description not provided in the model.* |  |
| CONTACTCELLULARPHONE | String |  | I/E |  | *Description not provided in the model.* |  |
| CONTACTWORKPHONE | String |  | I/E |  | *Description not provided in the model.* |  |
| CONTACTWORKEMAIL | String |  | I/E |  | *Description not provided in the model.* |  |
| DAY1 … DAY7 | String |  | I/E |  | (series of 28 fields) |  |
| DAYBEGINTIME | Time |  | I |  | *Description not provided in the model.* | 09:00 |
| DAYENDTIME | Time |  | I |  | *Description not provided in the model.* | 6:30 p.m. |
| DAYBEGINLUNCHPERIOD | Time |  | I |  | *Description not provided in the model.* | 1:00 p.m. |
| DAYENDLUNCHPERIOD | Time |  | I |  | *Description not provided in the model.* | 2:00 p.m. |
| CLOSINGID | ID |  | I |  | *Description not provided in the model.* | CLOSED\_CLI\_001\_01082012\_15082112 |
| CLOSINGSTARTDATE | Date (start) |  | I |  | *Description not provided in the model.* | 2012/08/01 |
| CLOSINGENDDATE | Date (end) |  | I |  | *Description not provided in the model.* | 2012/08/15 |
| CLOSINGDESCRIPTION | String |  | I |  | *Description not provided in the model.* |  |
| CLOSINGTIMEBEGIN | Time |  | I |  | *Description not provided in the model.* | 08:00 |
| CLOSINGTIMEEND | Time |  | I |  | *Description not provided in the model.* | 18:00 |
| GROUPNAME | String |  | I/E |  | *Description not provided in the model.* |  |
| FILLER1 … FILLER5 | Text |  | I/E |  | (series of 5 fields) |  |
| QUANTITY1 … QUANTITY5 | Real |  | I/E |  | (series of 5 fields) | -100.50 |
| LOGICAL1 … LOGICAL5 | Boolean |  | I/E |  | (series of 5 fields) | 1 |
| DATE1 … DATE5 | Date |  | I/E |  | (series of 5 fields) | 2012/01/16 |
| DATETIME1 … DATETIME5 | Date-time |  | I/E |  | (series of 5 fields) | 2012/01/16 08:00 |
| AREAID | Ref. |  | I/E | Area | *Description not provided in the model.* | REG\_001 |
| WORKSITEID | Ref. |  | I/E | Worksite | *Description not provided in the model.* | WS001 |

## Business closing period (BusinessClosingPeriod)

Definition of a closing period for a hotel location (e.g. closed in August).

**Identifier:** BUSINESSCLOSINGPERIODID · **Required:** BUSINESSCLOSINGPERIODID, STARTDATE, ENDDATE

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| BUSINESSLOCATIONID | Ref. |  | I/E | BusinessLocation | Identifier of the hotel location for which the closing period is declared (refers to BusinessLocation.businessLocationId). Business location id must be provided | CLI\_001 |
| BUSINESSCLOSINGPERIODID | ID | Yes | I/E |  | Identifier of the hotel location | CLOSED\_CLI\_001\_01082012\_15082112 |
| STARTDATE | Date (start) | Yes | I/E |  | Start date of the closing period | 01/08/2012 |
| ENDDATE | Date (end) | Yes | I/E |  | End date of the closing period | 15/08/2012 |
| DESCRIPTION | String |  | I/E |  | Description of the closing period |  |
| TIMEBEGIN | Time |  | I/E |  | Start time of the closing period | 08:00 |
| TIMEEND | Time |  | I/E |  | End time of the closing period | 18:00 |
| TIMEEXTENT | String |  | I |  | Type of daytime closing time ranges (can be a user-defined time range such as "08:00-18:00", or predefined types: <br/>DAY(1) From the end of the morning rest -> start of the evening rest (uses the hotel's opening schedule)<br/>MORNING(2) From the end of the morning rest -> start of the lunch rest (uses the hotel's opening schedule)<br/>AFTERNOON(3),EVENING(3) From the end of the lunch rest -> start of the evening rest (uses the hotel's opening schedule)<br/>MORNING\_EVENING(4) Creates 2 time ranges (Morning + Evening) (uses the hotel's opening schedule)<br>/FULLDAY(5),D(5) From 00:00 -> 23:59 <br/>FULLMORNING(6),AM(6) From 00:00 -> 12:00<br/>FULLEVENING(7),PM(7) From 12:00 -> 23:59 <br/>MULTIDAYS(8) creates a single date range from the end of the first morning's break to the start of the last evening's break (uses the hotel's opening schedule) | 1 |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |

## Depot closing period (DepotClosingPeriod)

**Identifier:** DEPOTCLOSINGPERIODID · **Required:** DEPOTCLOSINGPERIODID, STARTDATE, ENDDATE

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| DEPOTLOCATIONID | Ref. |  | I/E | DepotBusinessLocation | *Description not provided in the model.* |  |
| DEPOTCLOSINGPERIODID | ID | Yes | I/E |  | *Description not provided in the model.* |  |
| STARTDATE | Date (start) | Yes | I/E |  | *Description not provided in the model.* |  |
| ENDDATE | Date (end) | Yes | I/E |  | *Description not provided in the model.* |  |
| DESCRIPTION | String |  | I/E |  | *Description not provided in the model.* |  |
| TIMEBEGIN | Time |  | I/E |  | *Description not provided in the model.* |  |
| TIMEEND | Time |  | I/E |  | *Description not provided in the model.* |  |
| TIMEEXTENT | String |  | I |  | *Description not provided in the model.* |  |
| ACTION | String |  | I/E |  | *Description not provided in the model.* |  |
| ABBREVIATION | String |  | I/E |  | *Description not provided in the model.* |  |

Previous: [Resources](exchange-model-resources.md)
Next: [Customers](exchange-model-customers.md)

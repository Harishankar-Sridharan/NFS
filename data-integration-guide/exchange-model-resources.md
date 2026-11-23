---
description: "Exchange model reference: entities and fields of the Resources domain."
---

# Resources

## Human resource (HumanResource)

Definition of a resource (field worker, user, etc.)

**Identifier:** RESOURCEID · **Required:** RESOURCEID, RESOURCELASTNAME

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| RESOURCEID | ID | Yes | I/E |  | Resource identifier | TECH\_001 |
| RESOURCELASTNAME | String | Yes | I/E |  | Last name of the resource | MARTIN |
| RESOURCEFIRSTNAME | String |  | I/E |  | First name of the resource | Pierre |
| FUNCTIONID (synonym: RESOURCEJOBID, RESOURCETYPEID) | Ref. |  | I/E | ResourceType | Job held by this resource. Lets you group resources holding the same job type in the schedules and assign the same appointment priorities to all resources of the same job. |  |
| ADDRESS | Address |  | I/E |  | Starting postal address of the resource (street + street number) | 66 avenue du Maine |
| CITY | Address |  | I/E |  | City of the starting address of the resource | PARIS |
| CODEZONE | Address |  | I/E |  | Postcode of the starting address of the resource | 75014 |
| ADDRESSINFO | Address |  | I/E |  | Additional information for the starting address of the resource | 3ème étage, porte droite |
| COUNTRY | Address |  | I/E |  | ISO country code | FR, UK, DE, SP, CH etc |
| X | X coord. |  | I/E |  | X coordinate of the starting point of the resource (from geocoding, projected on a map) | 258470.17 |
| Y | Y coord. |  | I/E |  | Y coordinate of the starting point of the resource (from geocoding, projected on a map) | 6247669.8 |
| XGEO | Longitude |  | I/E |  | Geographic longitude of the starting point of the resource (GPS position) | 2.32168 |
| YGEO | Latitude |  | I/E |  | Geographic latitude of the starting point of the resource (GPS position) | 48.83928 |
| ADDRESS2 | Address |  | I/E |  | Return postal address of the resource (street + street number) | 66 avenue du Maine |
| CITY2 | Address |  | I/E |  | City of the return address of the resource | PARIS |
| CODEZONE2 | Address |  | I/E |  | Postcode of the return address of the resource | 75014 |
| ADDRESSINFO2 | Address |  | I/E |  | Additional information for the return address of the resource | 3ème étage, porte droite |
| COUNTRY2 | Address |  | I/E |  | ISO country code | FR, UK, DE, SP, CH etc |
| X2 | X coord. |  | I/E |  | X coordinate of the return point of the resource (from geocoding, projected on a map) | 258470.17 |
| Y2 | Y coord. |  | I/E |  | Y coordinate of the return point of the resource (from geocoding, projected on a map) | 6247669.8 |
| XGEO2 | Longitude |  | I/E |  | Geographic longitude of the return point of the resource (GPS position) | 2.32168 |
| YGEO2 | Latitude |  | I/E |  | Geographic latitude of the return point of the resource (GPS position) | 48.83928 |
| OPTIMIZABLE | Boolean |  | I/E |  | Defines whether the resource is optimizable / works in the field | 1 (optimizable), 0 (not optimizable) |
| AREAID | Ref. |  | I/E | Area | Region this resource belongs to | REG\_001 |
| WORKSITEID | Ref. |  | I/E | Worksite | Identifier of the main agency this resource is attached to | WKS\_001 |
| TEAMID | Ref. |  | I/E | Team | Identifier of the team this resource is attached to |  |
| SECTORID | Ref. list |  | I/E | Sector | Identifier of the sector this resource is attached to |  |
| WORKPHONE | String |  | I/E |  | Landline phone number of the resource (work) |  |
| HOMEPHONE | String |  | I/E |  | Landline phone number of the resource (personal) |  |
| WORKEMAIL | String |  | I/E |  | Email of the resource (work) |  |
| HOMEEMAIL | String |  | I/E |  | Email of the resource (personal) |  |
| CELLULARPHONE | String |  | I/E |  | Mobile phone number of the resource, for calls |  |
| CELLULAREMAIL | String |  | I/E |  | Mobile phone number of the resource, for sending emails |  |
| TITLE | String |  | I/E |  | Title of this resource (Mr., Mrs., Dr) | M. |
| MANPOWER | Integer |  | I/E |  | Indicates whether this resource is considered a single person or a group of several resources (subcontractors whose individual schedules are not managed) (min 1, max 10) | 1 |
| STARTWORKDATE | Date (start) |  | I/E |  | (Planned) start date of this resource's activity in the company | 01/01/2012 |
| DAY1BEGINTIME … DAY7BEGINTIME | Time |  | I/E |  | Day start time on Mondays in the standard week (HH:MM, or 00:00 if this day is not worked) (series of 7 fields) | 08:30 |
| DAY1ENDTIME … DAY7ENDTIME | Time |  | I/E |  | Day end time on Mondays in the standard week (HH:MM, or 00:00 if this day is not worked) (series of 7 fields) | 18:30 |
| DAY1ISWORKED … DAY7ISWORKED | Boolean |  | I/E |  | Defines whether Mondays are considered worked days (1: yes, 0: no) (series of 7 fields) | 1 |
| DAY1BEGINLUNCHPERIOD … DAY7BEGINLUNCHPERIOD | Time |  | I/E |  | Start time of the floating lunch break on Mondays in the standard week (HH:MM, or 00:00 if this day is not worked) (series of 7 fields) | 11:45 |
| DAY1ENDLUNCHPERIOD … DAY7ENDLUNCHPERIOD | Time |  | I/E |  | End time of the floating lunch break on Mondays in the standard week (HH:MM, or 00:00 if this day is not worked) (series of 7 fields) | 13:45 |
| DAY1LUNCHDURATION … DAY7LUNCHDURATION | Time |  | I/E |  | Duration of the lunch break on Mondays in the standard week (in minutes) (series of 7 fields) | 60 |
| DAY1ISHOTELNIGHT … DAY7ISHOTELNIGHT | Boolean |  | I/E |  | Is an overnight stay possible on Monday evenings? (series of 7 fields) | 0 |
| DAYISWORKED | Boolean |  | I/E |  | Default value defining whether the day is worked, whatever the day of the week | 1 |
| DAYISHOTELNIGHT | Boolean |  | I/E |  | Default value defining whether an overnight stay is possible, whatever the day of the week | 0 |
| DAYBEGINTIME | Time |  | I |  | Default value defining the day start time, whatever the day of the week | 08:30 |
| DAYENDTIME | Time |  | I |  | Default value defining the day end time, whatever the day of the week | 18:00 |
| DAYBEGINLUNCHPERIOD | Time |  | I |  | Default value defining the start time of the floating lunch break, whatever the day of the week | 11:45 |
| DAYENDLUNCHPERIOD | Time |  | I |  | Default value defining the end time of the floating lunch break, whatever the day of the week | 13:45 |
| DAYLUNCHDURATION | Time |  | I |  | Default value defining the lunch break duration, whatever the day of the week (in minutes) | 60 |
| MAXWORKINGHOURBYDAY | Time |  | I/E |  | Maximum number of working hours (on appointments) per day (in minutes or as a percentage of a given working day, depending on ISMAXWORKDURATIONWEEKDAYABSOLUTETIME) |  |
| MAXWORKINGHOURBYWEEK | Time |  | I/E |  | Maximum number of working hours (on appointments) per week (in minutes) |  |
| MAXMOVETIMETOGOTOFIRSTAPPT | Time |  | I/E |  | Maximum number of travel minutes allowed to reach the first appointment of the day |  |
| MAXMOVETIMETOGOFROMLASTAPPT | Time |  | I/E |  | Maximum number of travel minutes allowed to return from the last appointment of the day |  |
| MAXMOVETIMEHOURBYDAY | Time |  | I/E |  | Maximum number of travel minutes allowed each day |  |
| MAXMOVETIMEHOURBYWEEK | Time |  | I/E |  | Maximum number of travel minutes allowed each week |  |
| PRIORITYMANUALOPTIM | Ref. list |  | I/E |  | List of the intervention types to allow (value 1) for this field worker in manual placement | TT\_001;TT\_002 |
| PRIORITYREALTIMEOPTIM | Ref. list |  | I/E |  | List of the intervention types to allow (value 100) for this field worker in real-time assisted placement | TT\_001;TT\_002 |
| PRIORITYBATCHOPTIM | Ref. list |  | I/E |  | List of the intervention types to allow (value 100) for this field worker in automatic placement | TT\_001;TT\_002 |
| GRADETYPEID | Ref. |  | I/E |  | Experience level of the field worker (min 0, max 100) | 100 |
| MAXMOVEOVERRUN\_TIMETOFIRSTAPPT | Time |  | I/E |  | Maximum number of minutes allowed to leave home earlier and to travel to the first appointment of the day |  |
| MAXMOVEOVERRUN\_TIMEFROMLASTAPPT | Time |  | I/E |  | Maximum number of minutes allowed to return home later and to travel back from the last appointment of the day |  |
| USERLOGIN | String |  | I/E |  | Login of the resource if it is allowed to sign in to the application; providing an empty string deletes the user account for this resource |  |
| USERRESETPASSWORD | Boolean |  | I/E |  | Enables the request to update the password at the next sign-in. Works only for local users |  |
| IS\_USERLDAP | Boolean |  | I/E |  | Is the user's password stored in an LDAP directory? (1: yes, 0: no) / deprecated. Use Authentication mode instead | 0 |
| DAYISLUNCHLOCATED | Boolean |  | I/E |  | Default value defining whether the lunch break is located, whatever the day of the week | 0 |
| DAY1ISLUNCHLOCATED … DAY7ISLUNCHLOCATED | Boolean |  | I/E |  | Is the lunch break on Mondays specifically located? (series of 7 fields) | 0 |
| ENDWORKDATE | Date (end) |  | I/E |  | (Planned) end date of this resource's activity in the company, empty otherwise |  |
| XYNMEA | NMEA coord. |  | E |  | Geographic long/lat starting position of the resource (NMEA sentence used by some GPS devices) |  |
| XYNMEA2 | NMEA coord. |  | E |  | Geographic long/lat return position of the resource (NMEA sentence used by some GPS devices) |  |
| USERPROFILE | String |  | I/E |  | Rights profile that allows the resource to use or not use certain features (refers to the rights profiles) |  |
| USERHOMEPAGE | String |  | I/E |  | Home module when the resource signs in to Nomadia Field Service (1: Portal, 2: Planning, 3: Supervisor, 4: Administration, 5: Documentation, 8: My App 1, 9: My App 2) |  |
| GEOCODING\_TYPE | Geocoding |  | E |  | Geocoding type of the address (1: municipality, 2: street, 3: approximate street number, 4: exact street number, 5: geo-positioned) | 4 |
| GEOCODING\_SCORE | Geocoding |  | E |  | Geocoding score of the address between 0.0 and 1.0 | 0.855 |
| GEOCODING\_TYPE2 | Geocoding |  | E |  | Geocoding type of the address (1: municipality, 2: street, 3: approximate street number, 4: exact street number, 5: geo-positioned) | 4 |
| GEOCODING\_SCORE2 | Geocoding |  | E |  | Geocoding score of the address between 0.0 and 1.0 | 0.855 |
| BADGENUMBER | String |  | I/E |  | Employee number of the resource |  |
| QUALIFICATIONS | Ref. list |  | I/E | Qualification | List of skills permanently held by this resource | QUA\_001;QUA\_002 |
| AUTHORIZATIONS | Ref. list |  | I/E | Authorization | List of authorizations to visit a site/customer permanently held by this resource | HAB\_001;HAB\_002 |
| DESCRIPTION | String |  | I/E |  | Description of the field worker |  |
| ACTIVATEDATE | Date (start) |  | I/E |  | Activation start date | 01/01/2012 |
| DEACTIVATEDATE | Date (end) |  | I/E |  | Activation end date |  |
| ACTION | String |  | I/E |  | Action verb driving a specific import behavior (RETRIEVE\_JOB\_PRIORITIES\_LIMITS: retrieve all priorities and limits defined on a resource type and apply them to the current resource) |  |
| MAXOVERNIGHTBYWEEK | Integer |  | I/E |  | Maximum number of nights away from home per week |  |
| MINJOURNEYDURATIONTOSTAYOVERNIGHT | Duration |  | I/E |  | Minimum journey duration to stay overnight away from home (in minutes) |  |
| BUILDING | Address |  | I/E |  | Building name | Bat. A |
| BUILDING2 | Address |  | I/E |  | Building name | Bat. A |
| INITIALINPUT | Address |  | E |  | Initial address (address + postcode + city) | 66 avenue du Maine 75014 PARIS |
| INITIALINPUT2 | Address |  | E |  | Initial address (address + postcode + city) | 66 avenue du Maine 75014 PARIS |
| LABEL1 … LABEL5 | String |  | I/E |  | Dynamic resource name (series of 5 fields) |  |
| DISTRICT | Address |  | I/E |  | Département (district) |  |
| DISTRICT2 | Address |  | I/E |  | Département (district) |  |
| TRAVELCOSTFACTOR | Real |  | I/E |  | Sensitivity to travel cost. This factor applies to the optimization cost per kilometer for this particular resource | 1.0 (standard) 0.5 (cost per kilometer halved)... ; default: 1.0 |
| ISWORKDURATIONMORNING | Boolean |  | I/E |  | The trip from home to the first appointment is included | 0/1/O/N/Y/TRUE/FALSE ; default: 1 |
| ISWORKDURATIONEVENING | Boolean |  | I/E |  | The trip from the last appointment to home is included | 0/1/O/N/Y/TRUE/FALSE ; default: 1 |
| EXTRAFILLER1 … EXTRAFILLER15 | Text |  | I/E |  | Free data field of type text (alphanumeric) (series of 15 fields) |  |
| EXTRAQUANTITY1 … EXTRAQUANTITY15 | Real |  | I/E |  | Free data field of type number (real) (series of 15 fields) | -100.50 |
| EXTRALOGICAL1 … EXTRALOGICAL15 | Boolean |  | I/E |  | Free data field of type yes/no (Boolean) 1/0 or O/N or true/false (series of 15 fields) | 1 |
| EXTRADATE1 … EXTRADATE15 | Date |  | I/E |  | Free data field of type Date (series of 15 fields) | 16/01/2012 |
| EXTRADATETIME1 … EXTRADATETIME15 | Date-time |  | I/E |  | Free data field of type Date/Time (same date as EXTRADATE1) (series of 15 fields) | 2012/01/16 08:00 |
| USUALVEHICLEID | Ref. |  | I/E | Vehicle | Usual vehicle ID |  |
| JOBS (synonym: JOBIDS) | Ref. list |  | I | ResourceJobProfile | List of job IDs to assign to the field worker. A "job" is a predefined set of task priorities linked to a resource type, so the expected IDs are resource type IDs. If priorities are defined on the same intervention type across several jobs, they are merged to keep only the highest one (best-value mode) | TECHTYPE\_A;TECHTYPE\_B |
| MOVESPEED | Real |  | I/E |  | Travel speed factor of the field worker (positive value) |  |
| EXECUTIONSPEED | Integer |  | I/E |  | Execution speed of the field worker for any type of task |  |
| LASTUPDATEUSER | Ref. |  | E | HumanResource | Identifier of the field worker who last updated this user/field worker |  |
| LASTUPDATEDATE | Date |  | I/E |  | Date of the last update of this user/field worker |  |
| NOTIFYBYEMAIL | Boolean |  | I/E |  | Whether the field worker must be notified by email |  |
| NOTIFYBYPHONE | Boolean |  | I/E |  | Whether the field worker must be notified by phone |  |
| NOTIFIABLE | Boolean |  | I/E |  | Whether the field worker must be notified |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| PERMANENTEQUIPMENTID | Ref. |  | E | Equipment | ID of the permanently assigned equipment (assigned to a resource with no time limit) |  |
| PHOTO | String |  | E |  | HTTP URL of the field worker's profile photo |  |
| PERIMETERAREAS (synonym: PERIMETERAREAIDS) | Ref. list |  | I/E | Area | Regions of the perimeter | REG001;REG002 |
| PERIMETERWORKSITES (synonym: PERIMETERWORKSITEIDS) | Ref. list |  | I/E | Worksite | Work sites of the perimeter | WS001;WS002 |
| PERIMETERTEAMS (synonym: PERIMETERTEAMIDS) | Ref. list |  | I/E | Team | Teams of the perimeter | TEAM01;TEAM02 |
| TRAVELFIRSTLASTCOSTFACTOR | Real |  | I/E |  | Index used to differentiate resources according to their sensitivity to the first and last trip of a route. This factor is applied to the optimization parameter "Extra cost per kilometer for the first or last trip". When the extra cost is 0, this sensitivity has no effect. | 1.0 (standard) ; default: 1.0 |
| STOPPOINTDURATION (synonym: DEFAULTDURATION) | Duration |  | I/E |  | Duration of the express unavailability | 30 ; default: 5 |
| STOPPOINTUNAVAILABILITYTYPE (synonym: DEFAULTUNAVAILABILITYTYPE) | Ref. |  | I/E | UnavailabilityType | Unavailability type identifier | UTYPE01 |
| STOPPOINTADDRESS | Address |  | I/E |  | Starting postal address of the resource (street + street number) | 66 avenue du Maine |
| STOPPOINTCITY | Address |  | I/E |  | City of the starting address of the resource | PARIS |
| STOPPOINTCODEZONE | Address |  | I/E |  | Postcode of the starting address of the resource | 75014 |
| STOPPOINTADDRESSINFO | Address |  | I/E |  | Additional information for the starting address of the resource | 3ème étage, porte droite |
| STOPPOINTCOUNTRY | Address |  | I/E |  | ISO country code | FR, UK, DE, SP, CH etc. |
| STOPPOINTX | X coord. |  | I/E |  | X coordinate of the starting point of the resource (from geocoding, projected on a map) | 258470.17 |
| STOPPOINTY | Y coord. |  | I/E |  | Y coordinate of the starting point of the resource (from geocoding, projected on a map) | 6247669.8 |
| STOPPOINTXGEO | Longitude |  | I/E |  | Geographic longitude of the starting point of the resource (GPS position) | 2.32168 |
| STOPPOINTYGEO | Latitude |  | I/E |  | Geographic latitude of the starting point of the resource (GPS position) | 48.83928 |
| STOPPOINTXYNMEA | NMEA coord. |  | E |  | Geographic long/lat starting position of the resource (NMEA sentence used by some GPS devices) |  |
| STOPPOINTGEOCODING\_TYPE | Geocoding |  | E |  | Geocoding type of the address (1: municipality, 2: street, 3: approximate street number, 4: exact street number, 5: geo-positioned) | 4 |
| STOPPOINTGEOCODING\_SCORE | Geocoding |  | E |  | Geocoding score of the address between 0.0 and 1.0 | 0,855 |
| STOPPOINTBUILDING | Address |  | I/E |  | Building name | Bat. A |
| STOPPOINTINITIALINPUT | Address |  | E |  | Initial address (address + postcode + city) | 66 avenue du Maine 75014 PARIS |
| STOPPOINTDISTRICT | Address |  | I/E |  | Département (district) |  |
| EXECUTIONSPEEDFACTOR | Real |  | I/E |  | Sensitivity to visit duration cost. This factor applies to the visit duration for this particular field worker. 1.0 (standard) 0.5 (visit twice as fast) | 1.0 (standard) 0.5 (duration cost halved)... ; default: 1.0 |
| DEPRECATEDID | Ref. |  | I | HumanResource | Used to replace one resource reference with another (when the key changes in the external reference data) | HR\_001 |
| DUTYSECTORS | Ref. list |  | I/E | DutySector | Identifiers of the on-call duty sectors for this field worker | DS001,DS002 |
| SECTORS | Ref. list |  | I/E | Worksite | Identifiers of the sectors for this resource | WS001,WS002 |
| MAXOVERRUNMORNINGOVERNIGHT | Duration |  | I/E |  | Maximum morning overrun duration to justify an overnight stay | 00:45 |
| MAXOVERRUNEVENINGOVERNIGHT | Duration |  | I/E |  | Maximum evening overrun duration to justify an overnight stay | 00:45 |
| AUTHENTICATIONMODE | String |  | I/E |  | Preferred authentication mode for this user: can be SSO, LDAP, BCRYPT, NONE or an empty string. Warning: local passwords are erased when a user is switched to SSO/LDAP mode | SSO |
| MAXWORKINGHOURBYDAY1 … MAXWORKINGHOURBYDAY7 | Duration |  | I/E |  | Maximum number of working hours (on appointments) per monday (in minutes or as a percentage of a given working day, depending on ISMAXWORKDURATIONWEEKDAYABSOLUTETIME) (series of 7 fields) |  |
| ISMAXWORKINGHOURBYDAYABSOLUTETIME | Boolean |  | I/E |  | Is the maximum number of working hours expressed in absolute terms? (in minutes if yes, otherwise as a percentage of the duration of a given working day) | 0/1/O/N/Y/TRUE/FALSE ; default: 1 |
| MAXDAILYBATCHWORKLOADPERCENT | Integer |  | I/E |  | Maximum daily batch workload percentage |  |
| CUTOFFDELAYDAY | Integer |  | I/E |  | Cutoff delay |  |
| CUTOFFDELAYTODAYMINUTE | Time |  | I/E |  | Cutoff delay (minutes) |  |
| MAXMOVEDISTANCEKMDAY | Integer |  | I/E |  | Maximum travel distance in km per day |  |
| MAXMOVEDISTANCEKMWEEK | Integer |  | I/E |  | Maximum travel distance in km per week |  |
| MULTIPLICATOR | Integer |  | I |  | Entity multiplier (number of resources to duplicate - fields that must follow an indexing pattern must indicate it as follows: "MY\_VALUE\_{0,number,00}" where {0,number,00} is the MessageFormat pattern for 2 digits) | MY\_VALUE\_{0,number,00} |
| LUNCHUSEDTORELOAD | Boolean |  | I/E |  | Is this lunch break used to reload? |  |
| DAYISNIGHTWORK | Boolean |  | I/E |  | Default value to determine whether night work is performed on the day of the week | 0 |
| DAY1ISNIGHTWORK … DAY7ISNIGHTWORK | Boolean |  | I/E |  | Is night work performed on day n (evening; 1 = Monday … 7 = Sunday)? (series of 7 fields) | 0 |
| NEXTMAXWORKLOAD | Integer |  | I/E |  | Next maximum workload |  |
| NEXTMAXWORKLOADDAY | Integer |  | I/E |  | Day of the next maximum workload |  |
| NEXTMAXWORKLOAD2 | Integer |  | I/E |  | Next maximum workload 2 |  |
| NEXTMAXWORKLOAD2DAY | Integer |  | I/E |  | Day of the next maximum workload 2 |  |
| MORNINGBUSINESSLOCATIONID | Ref. |  | I/E | BusinessLocation | *Description not provided in the model.* | MLOC |
| DAY1MORNINGBUSINESSLOCATIONID … DAY7MORNINGBUSINESSLOCATIONID | Ref. |  | I/E | BusinessLocation | (series of 7 fields) |  |
| EVENINGBUSINESSLOCATIONID | Ref. |  | I/E | BusinessLocation | *Description not provided in the model.* | ELOC |
| DAY1EVENINGBUSINESSLOCATIONID … DAY7EVENINGBUSINESSLOCATIONID | Ref. |  | I/E | BusinessLocation | (series of 7 fields) |  |
| DEPOTBUSINESSLOCATIONID | Ref. |  | I/E | BusinessLocation | *Description not provided in the model.* | DEPOT |
| DAY1DEPOTBUSINESSLOCATIONID … DAY7DEPOTBUSINESSLOCATIONID | Ref. |  | I/E | BusinessLocation | (series of 7 fields) |  |

<!-- REVIEW: in MAXWORKINGHOURBYDAY1 … MAXWORKINGHOURBYDAY7 the French source reads "par monday" (untranslated English word); translated here as "per monday", probably meant "per day (1 = Monday … 7 = Sunday)". -->

## Subcontractor (SubContractor)

Definition of the supplier entity

**Identifier:** — · **Required:** SUBCONTRACTORID, SUBCONTRACTORNAME

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| SUBCONTRACTORID | String | Yes | I/E |  | Supplier identifier | SC001 |
| SUBCONTRACTORNAME | String | Yes | I/E |  | Name of the subcontractor |  |
| DESCRIPTION | String |  | I/E |  | Description |  |
| AREAID | Ref. |  | I/E | Area | Region the supplier belongs to | REG\_001 |
| WORKSITEID | Ref. |  | I/E | Worksite | Agency the supplier belongs to | WKS\_001 |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the subcontractor (0,"N",false) | 1 ; default: 1 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| ADDRESS | Address |  | I/E |  | Email address of the supplier (street + number) | 66 avenue du Maine |
| CITY | Address |  | I/E |  | City of the supplier's address | PARIS |
| CODEZONE | Address |  | I/E |  | Postcode of the supplier | 75014 |
| ADDRESSINFO | Address |  | I/E |  | Additional address of the supplier | 3ème étage, porte droite |
| COUNTRY | Address |  | I/E |  | ISO country code | FR, UK, DE, SP, CH etc. |
| X | X coord. |  | I/E |  | Geographic X coordinate of the supplier (from geocoding, in projected coordinates) | 258470.17 |
| Y | Y coord. |  | I/E |  | Geographic Y coordinate of the supplier (from geocoding, in projected coordinates) | 6247669.8 |
| XGEO | Longitude |  | I/E |  | Longitude of the supplier (GPS) | 2.32168 |
| YGEO | Latitude |  | I/E |  | Latitude of the supplier (GPS) | 48.83928 |
| XYNMEA | NMEA coord. |  | E |  | Long/lat of the supplier (NMEA sentence used by some GPS devices) |  |
| GEOCODING\_TYPE | Geocoding |  | E |  | Geocoding type of the address (1: municipality, 2: street, 3: approximate street number, 4: exact street number, 5: geo-positioned) | 4 |
| GEOCODING\_SCORE | Geocoding |  | E |  | Geocoding score of the address between 0.0 and 1.0 | 0,855 |
| ADDR\_CHECKED | Integer |  | I |  | Has the position been validated? (0: no, 1: yes) | 0 ; default: 0 |
| BUILDING | Address |  | I/E |  | Building name | Bat. A |
| INITIALINPUT | Address |  | E |  | Initial address (address + postcode + city) | 66 avenue du Maine 75014 PARIS |
| DISTRICT | Address |  | I/E |  | Département (district) |  |
| CONTACTLASTNAME | String |  | I/E |  | Name of the main contact managing this supplier |  |
| CONTACTFIRSTNAME | String |  | I/E |  | Name of the main contact managing this supplier |  |
| CONTACTCELLULARPHONE | String |  | I/E |  | Mobile number to reach the main contact of this supplier |  |
| CONTACTPHONE | String |  | I/E |  | Landline number to reach this supplier on site |  |
| CONTACTEMAIL | String |  | I/E |  | Email address of the main contact of this supplier |  |
| CONTACTFAX | String |  | I/E |  | Fax number of the main contact of this supplier |  |
| FUNCTIONID | Ref. |  | I/E | ResourceFunction | Job type of the supplier |  |

<!-- REVIEW: in SubContractor, the ADDRESS description says "Adresse e-mail du fournisseur (rue + numéro)" (email address) although the field is the street address; CONTACTFIRSTNAME has the same description as CONTACTLASTNAME. Both kept as in the French source. -->

## Resource type (ResourceType)

Definition of a resource type, used to group field workers in the schedules

**Identifier:** RESOURCETYPEID · **Required:** RESOURCETYPEID, RESOURCETYPENAME

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| RESOURCETYPEID | ID | Yes | I/E |  | Resource type identifier |  |
| RESOURCETYPENAME | String | Yes | I/E |  | Name of the resource type as it appears to the user |  |
| DESCRIPTION | String |  | I/E |  | Comment describing this resource type |  |
| PRIORITYMANUALOPTIM | String |  | I/E |  | List of the intervention types to allow (value 1) for this field worker in manual placement | TT\_001;TT\_002 |
| PRIORITYREALTIMEOPTIM | String |  | I/E |  | List of the intervention types to allow (value 100) for this field worker in real-time assisted placement | TT\_001;TT\_002 |
| PRIORITYBATCHOPTIM | String |  | I/E |  | List of the intervention types to allow (value 100) for this field worker in automatic placement | TT\_001;TT\_002 |
| MAXWORKINGHOURBYDAY | Time |  | I/E |  | Maximum number of working hours (on appointments) per day (in minutes or as a percentage of a given working day, depending on ISMAXWORKDURATIONWEEKDAYABSOLUTETIME) |  |
| MAXWORKINGHOURBYWEEK | Time |  | I/E |  | Maximum number of working hours (on appointments) per week (in minutes or as a percentage of a given working day, depending on ISMAXWORKDURATIONWEEKDAYABSOLUTETIME) |  |
| MAXMOVETIMETOGOTOFIRSTAPPT | Time |  | I/E |  | Maximum number of travel minutes allowed to reach the first appointment of the day |  |
| MAXMOVETIMETOGOFROMLASTAPPT | Time |  | I/E |  | Maximum number of travel minutes allowed to return from the last appointment of the day |  |
| MAXMOVETIMEHOURBYDAY | Time |  | I/E |  | Maximum number of travel minutes allowed each day |  |
| MAXMOVETIMEHOURBYWEEK | Time |  | I/E |  | Maximum number of travel minutes allowed each week |  |
| MAXMOVEOVERRUN\_TIMETOFIRSTAPPT | Time |  | I/E |  | Maximum number of minutes allowed to leave home earlier and to travel to the first appointment of the day |  |
| MAXMOVEOVERRUN\_TIMEFROMLASTAPPT | Time |  | I/E |  | Maximum number of minutes allowed to return home later and to travel back from the last appointment of the day |  |
| MAXOVERNIGHTBYWEEK | String |  | I/E |  | Maximum number of nights away from home per week |  |
| MINJOURNEYDURATIONTOSTAYOVERNIGHT | Duration |  | I/E |  | Minimum journey duration to stay overnight away from home (in minutes) |  |
| TRAVELCOSTFACTOR | Real |  | I/E |  | Sensitivity to travel cost. This factor applies to the optimization cost per kilometer for this particular resource | 1.0 (standard) 0.5 (cost per kilometer halved)... ; default: 1.0 |
| ISWORKDURATIONMORNING | Boolean |  | I/E |  | The trip from home to the first appointment is included | 0/1/O/N/Y/TRUE/FALSE ; default: 1 |
| ISWORKDURATIONEVENING | Boolean |  | I/E |  | The trip from the last appointment to home is included | 0/1/O/N/Y/TRUE/FALSE ; default: 1 |
| MAXWORKINGHOURBYDAY1 … MAXWORKINGHOURBYDAY7 | Duration |  | I/E |  | Maximum number of working hours (on appointments) per monday (in minutes or as a percentage of a given working day, depending on ISMAXWORKDURATIONWEEKDAYABSOLUTETIME) (series of 7 fields) |  |
| ISMAXWORKINGHOURBYDAYABSOLUTETIME | Boolean |  | I/E |  | Is the maximum number of working hours expressed in absolute terms? (in minutes if yes, otherwise as a percentage of the duration of a given working day) | 0/1/O/N/Y/TRUE/FALSE ; default: 1 |
| MAXDAILYBATCHWORKLOADPERCENT | Integer |  | I/E |  | Maximum daily batch workload percentage |  |
| MAXMOVEDISTANCEKMDAY | Integer |  | I/E |  | Maximum travel distance in km per day |  |
| MAXMOVEDISTANCEKMWEEK | Integer |  | I/E |  | Maximum travel distance in km per week |  |
| CUTOFFDELAYDAY | Integer |  | I/E |  | Cutoff delay |  |
| CUTOFFDELAYTODAYMINUTE | Time |  | I/E |  | Cutoff delay (minutes) |  |
| WORKWEEKTYPEID | Ref. |  | I/E | WorkWeekType | External identifier for work week types | SPECIAL\_WEEK01 |
| DEFAULT\_LOCATION | String |  | I/E |  | Default location of this resource type (0: at a given address, 1: at home, 2: at the agency, 3: no location needed) |  |
| AREAID | Ref. |  | I/E | Area | Region this resource type belongs to | REG\_001 |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1 ; default: 1 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| TRAVELFIRSTLASTCOSTFACTOR | Real |  | I/E |  | Index used to differentiate resources according to their sensitivity to the first and last trip of a route. This factor is applied to the optimization parameter "Extra cost per kilometer for the first or last trip". When the extra cost is 0, this sensitivity has no effect. | 1.0 (standard) ; default: 1.0 |
| GROUPNAME | String |  | I/E |  | Group name |  |
| NEXTMAXWORKLOAD | Integer |  | I/E |  | Next maximum workload |  |
| NEXTMAXWORKLOADDAY | Integer |  | I/E |  | Day of the next maximum workload |  |
| NEXTMAXWORKLOAD2 | Integer |  | I/E |  | Next maximum workload 2 |  |
| NEXTMAXWORKLOAD2DAY | Integer |  | I/E |  | Day of the next maximum workload 2 |  |

## Resource type (function) (ResourceFunction)

Definition of a function, used to group resources in the schedules

**Identifier:** FUNCTIONID · **Required:** FUNCTIONID, FUNCTIONNAME

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| FUNCTIONID | ID | Yes | I/E |  | Function identifier |  |
| FUNCTIONNAME | String | Yes | I/E |  | Name of the function as it appears to the user |  |
| DESCRIPTION | String |  | I/E |  | Comment describing the function |  |
| PRIORITYMANUALOPTIM | String |  | I/E |  | List of the intervention types allowed (value 1) for this function in manual placement | TT\_001;TT\_002 |
| PRIORITYREALTIMEOPTIM | String |  | I/E |  | List of the intervention types allowed (value 100) for this function in assisted real-time placement | TT\_001;TT\_002 |
| PRIORITYBATCHOPTIM | String |  | I/E |  | List of the intervention types allowed (value 100) for this function in automatic placement | TT\_001;TT\_002 |
| MAXWORKINGHOURBYDAY | Time |  | I/E |  | Maximum number of working hours (on appointments) per day (in minutes or as a percentage of a given working day, depending on ISMAXWORKDURATIONWEEKDAYABSOLUTETIME) |  |
| MAXWORKINGHOURBYWEEK | Time |  | I/E |  | Maximum number of working hours (on appointments) per week (in minutes or as a percentage of a given working day, depending on ISMAXWORKDURATIONWEEKDAYABSOLUTETIME) |  |
| MAXMOVETIMETOGOTOFIRSTAPPT | Time |  | I/E |  | Maximum number of travel minutes allowed to reach the first appointment of the day |  |
| MAXMOVETIMETOGOFROMLASTAPPT | Time |  | I/E |  | Maximum number of travel minutes allowed to return from the last appointment of the day |  |
| MAXMOVETIMEHOURBYDAY | Time |  | I/E |  | Maximum number of travel minutes allowed each day |  |
| MAXMOVETIMEHOURBYWEEK | Time |  | I/E |  | Maximum number of travel minutes allowed each week |  |
| MAXMOVEOVERRUN\_TIMETOFIRSTAPPT | Time |  | I/E |  | Maximum number of minutes allowed to leave home earlier and to travel to the first appointment of the day |  |
| MAXMOVEOVERRUN\_TIMEFROMLASTAPPT | Time |  | I/E |  | Maximum number of minutes allowed to return home later and to travel back from the last appointment of the day |  |
| MAXOVERNIGHTBYWEEK | String |  | I/E |  | Maximum number of nights away from home per week |  |
| MINJOURNEYDURATIONTOSTAYOVERNIGHT | Duration |  | I/E |  | Minimum journey duration to stay overnight away from home (in minutes) |  |
| TRAVELCOSTFACTOR | Real |  | I/E |  | Sensitivity to travel cost. This factor applies to the optimization cost per kilometer for this particular resource | 1.0 (standard) 0.5 (cost per kilometer halved)... ; default: 1.0 |
| ISWORKDURATIONMORNING | Boolean |  | I/E |  | The trip from home to the first appointment is included | 0/1/O/N/Y/TRUE/FALSE ; default: 1 |
| ISWORKDURATIONEVENING | Boolean |  | I/E |  | The trip from the last appointment to home is included | 0/1/O/N/Y/TRUE/FALSE ; default: 1 |
| MAXWORKINGHOURBYDAY1 … MAXWORKINGHOURBYDAY7 | Duration |  | I/E |  | Maximum number of working hours (on appointments) per monday (in minutes or as a percentage of a given working day, depending on ISMAXWORKDURATIONWEEKDAYABSOLUTETIME) (series of 7 fields) |  |
| ISMAXWORKINGHOURBYDAYABSOLUTETIME | Boolean |  | I/E |  | Is the maximum number of working hours expressed in absolute terms? (in minutes if yes, otherwise as a percentage of the duration of a given working day) | 0/1/O/N/Y/TRUE/FALSE ; default: 1 |
| MAXDAILYBATCHWORKLOADPERCENT | Integer |  | I/E |  | Maximum daily batch workload percentage |  |
| MAXMOVEDISTANCEKMDAY | Integer |  | I/E |  | Maximum travel distance in km per day |  |
| MAXMOVEDISTANCEKMWEEK | Integer |  | I/E |  | Maximum travel distance in km per week |  |
| CUTOFFDELAYDAY | Integer |  | I/E |  | Cutoff delay |  |
| CUTOFFDELAYTODAYMINUTE | Time |  | I/E |  | Cutoff delay (minutes) |  |
| WORKWEEKTYPEID | Ref. |  | I/E | WorkWeekType | External identifier for work week types | SPECIAL\_WEEK01 |
| DEFAULT\_LOCATION | String |  | I/E |  | Default location for this function (0: at the given address, 1: at home, 2: at the agency, 3: not required) |  |
| AREAID | Ref. |  | I/E | Area | Region this function belongs to | REG\_001 |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1 ; default: 1 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| TRAVELFIRSTLASTCOSTFACTOR | Real |  | I/E |  | Index used to differentiate resources according to their sensitivity to the first and last trip of a route. This factor is applied to the optimization parameter "Extra cost per kilometer for the first or last trip". When the extra cost is 0, this sensitivity has no effect. | 1.0 (standard) ; default: 1.0 |
| GROUPNAME | String |  | I/E |  | Group name |  |
| NEXTMAXWORKLOAD | Integer |  | I/E |  | *Description not provided in the model.* |  |
| NEXTMAXWORKLOADDAY | Integer |  | I/E |  | *Description not provided in the model.* |  |
| NEXTMAXWORKLOAD2 | Integer |  | I/E |  | *Description not provided in the model.* |  |
| NEXTMAXWORKLOAD2DAY | Integer |  | I/E |  | *Description not provided in the model.* |  |

## Resource type priority (ResourcetypePriority)

Assignment of priorities per intervention type and per job type

**Identifier:** — · **Required:** PRIORITY\_JOBID, PRIORITY\_TASK\_TYPEID, PRIORITYMANUALOPTIM, PRIORITYREALTIMEOPTIM, PRIORITYBATCHOPTIM

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| PRIORITY\_JOBID | Ref. | Yes | I/E | ResourceType | Identifier of the job held by the resources whose assignment priorities must be updated for each intervention type |  |
| PRIORITY\_TASK\_TYPEID (synonym: PRIORITY\_TASK\_TYPE\_ID) | Ref. | Yes | I/E | TaskType | Intervention type identifier | TT\_001 |
| PRIORITYMANUALOPTIM | Integer | Yes | I/E |  | Value to assign in manual placement of the appointment (0 or 1) | 1 |
| PRIORITYREALTIMEOPTIM | Integer | Yes | I/E |  | Value to assign in assisted real-time placement of the appointment (0 to 100) | 100 |
| PRIORITYBATCHOPTIM | Integer | Yes | I/E |  | Value to assign in automatic placement of the appointment (0 to 100. 0 | 100 |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |

## Resource type priority group (ResourcetypeGroupPriority)

Assignment of priorities per intervention type group and per job type group

**Identifier:** — · **Required:** PRIORITY\_JOBID, PRIORITY\_TASK\_TYPE\_GROUPID, PRIORITYMANUALOPTIM, PRIORITYREALTIMEOPTIM, PRIORITYBATCHOPTIM

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| PRIORITY\_JOBID | Ref. | Yes | I | ResourceType | Identifier of the job held by the resources whose assignment priorities must be updated for each intervention type group |  |
| PRIORITY\_TASK\_TYPE\_GROUPID (synonym: PRIORITY\_TASK\_TYPE\_GROUP\_ID) | Ref. | Yes | I | TaskTypeGroup | Intervention group identifier | TT\_001 |
| PRIORITYMANUALOPTIM | Integer | Yes | I |  | Value to assign in manual placement of the appointment (0 or 1) | 1 |
| PRIORITYREALTIMEOPTIM | Integer | Yes | I |  | Value to assign in assisted real-time placement of the appointment (0 to 100) | 100 |
| PRIORITYBATCHOPTIM | Integer | Yes | I |  | Value to assign in automatic placement of the appointment (0 to 100. 0 | 100 |
| ACTION | String |  | I |  | Action verb to delete the record (DELETE) |  |

## Job type (ResourceJobType)

Definition of a job type, used to group them in the schedules

**Identifier:** JOBTYPEID · **Required:** JOBTYPEID, JOBTYPENAME

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| JOBTYPEID | ID | Yes | I/E |  | Job type identifier |  |
| JOBTYPENAME | String | Yes | I/E |  | Name of the job type as it appears to the user |  |
| DESCRIPTION | String |  | I/E |  | Comment describing the job type |  |
| PRIORITYMANUALOPTIM | String |  | I/E |  | List of the intervention types allowed (value 1) for this job type in manual placement | TT\_001;TT\_002 |
| PRIORITYREALTIMEOPTIM | String |  | I/E |  | List of the intervention types allowed (value 100) for this job type in assisted real-time placement | TT\_001;TT\_002 |
| PRIORITYBATCHOPTIM | String |  | I/E |  | List of the intervention types allowed (value 100) for this job type in automatic placement | TT\_001;TT\_002 |
| WORKWEEKTYPEID | Ref. |  | I/E | WorkWeekType | External identifier for work week types | SPECIAL\_WEEK01 |
| DEFAULT\_LOCATION | String |  | I/E |  | Default location for this job type (0: at the given address, 1: at home, 2: at the agency, 3: not required) |  |
| AREAID | Ref. |  | I/E | Area | Region this job type belongs to | REG\_001 |
| ACTIVE | String |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1 ; default: 1 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| GROUPNAME | String |  | I/E |  | Group name |  |
| DEPRECATEDID | Ref. |  | I | ResourceJobType | Used to replace one task type reference with another (when the key changes in the external reference data) | JB\_001 |

## Job type priority (JobTypePriority)

Assignment of priorities per intervention type and per job

**Identifier:** — · **Required:** JOBID, TASKTYPEID, PRIORITYMANUALOPTIM, PRIORITYREALTIMEOPTIM, PRIORITYBATCHOPTIM

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| JOBID | Ref. | Yes | I/E | ResourceType | Identifier of the position held by the job types whose priority assignment for each intervention type must be updated |  |
| TASKTYPEID | Ref. | Yes | I/E | TaskType | Intervention type identifier | TT\_001 |
| PRIORITYMANUALOPTIM | Integer | Yes | I/E |  | Value to assign in manual placement of the appointment (0 or 1) | 1 |
| PRIORITYREALTIMEOPTIM | Integer | Yes | I/E |  | Value to assign in assisted real-time placement of the appointment (0 to 100) | 100 |
| PRIORITYBATCHOPTIM | Integer | Yes | I/E |  | Value to assign in automatic placement of the appointment (0 to 100. 0 | 100 |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |

## Job type of the priority group (JobTypeGroupPriority)

Assignment of priorities per intervention group type and per job group

**Identifier:** — · **Required:** JOBID, TASKTYPEGROUPID, PRIORITYMANUALOPTIM, PRIORITYREALTIMEOPTIM, PRIORITYBATCHOPTIM

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| JOBID | Ref. | Yes | I | ResourceType | Identifier of the position held by the job types whose priority assignment for each intervention type must be updated |  |
| TASKTYPEGROUPID | Ref. | Yes | I | TaskTypeGroup | Intervention group identifier | TT\_001 |
| PRIORITYMANUALOPTIM | Integer | Yes | I |  | Value to assign in manual placement of the appointment (0 or 1) | 1 |
| PRIORITYREALTIMEOPTIM | Integer | Yes | I |  | Value to assign in assisted real-time placement of the appointment (0 to 100) | 100 |
| PRIORITYBATCHOPTIM | Integer | Yes | I |  | Value to assign in automatic placement of the appointment (0 to 100. 0 | 100 |
| ACTION | String |  | I |  | Action verb to delete the record (DELETE) |  |

## Resource type priority (FunctionPriority)

Assignment of priorities per intervention type and per job type

**Identifier:** — · **Required:** FUNCTIONID, TASKTYPEID, PRIORITYMANUALOPTIM, PRIORITYREALTIMEOPTIM, PRIORITYBATCHOPTIM

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| FUNCTIONID | Ref. | Yes | I/E | ResourceFunction | Identifier of the position held by the job types whose priority assignment for each intervention type must be updated |  |
| TASKTYPEID | Ref. | Yes | I/E | TaskType | Intervention type identifier | TT\_001 |
| PRIORITYMANUALOPTIM | Integer | Yes | I/E |  | Value to assign in manual placement of the appointment (0 or 1) | 1 |
| PRIORITYREALTIMEOPTIM | Integer | Yes | I/E |  | Value to assign in assisted real-time placement of the appointment (0 to 100) | 100 |
| PRIORITYBATCHOPTIM | Integer | Yes | I/E |  | Value to assign in automatic placement of the appointment (0 to 100. 0 | 100 |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |

## Job type priority group (FunctionGroupPriority)

Assignment of priorities per intervention type group and per job type group

**Identifier:** — · **Required:** FUNCTIONID, TASKTYPEGROUPID, PRIORITYMANUALOPTIM, PRIORITYREALTIMEOPTIM, PRIORITYBATCHOPTIM

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| FUNCTIONID | Ref. | Yes | I | ResourceFunction | Identifier of the position held by the job types whose priority assignment for each intervention type must be updated |  |
| TASKTYPEGROUPID | Ref. | Yes | I | TaskTypeGroup | Intervention group identifier | TT\_001 |
| PRIORITYMANUALOPTIM | Integer | Yes | I |  | Value to assign in manual placement of the appointment (0 or 1) | 1 |
| PRIORITYREALTIMEOPTIM | Integer | Yes | I |  | Value to assign in assisted real-time placement of the appointment (0 to 100) | 100 |
| PRIORITYBATCHOPTIM | Integer | Yes | I |  | Value to assign in automatic placement of the appointment (0 to 100. 0 | 100 |
| ACTION | String |  | I |  | Action verb to delete the record (DELETE) |  |

<!-- REVIEW: in the priority entities above (ResourcetypePriority through FunctionGroupPriority), the PRIORITYBATCHOPTIM description is truncated in the French source ("(0 à 100. 0"); kept as is. The same source has two sections titled "Priorité du type d'intervenant"-style names that differ only slightly (ResourcetypePriority and FunctionPriority); both translated as "Resource type priority". -->

## Field worker skills (ResourceQualification)

Definition of the skills of resources

**Identifier:** — · **Required:** QUALIFICATIONID, RESOURCEID

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| QUALIFICATIONID | Ref. | Yes | I/E | Qualification | Skill identifier | QUA\_001 |
| RESOURCEID | Ref. | Yes | I/E | HumanResource | Identifier of the resource that has this skill | TECH\_001 |
| STARTDATE (synonym: START\_DATE, DATE\_START) | Date (start) |  | I/E |  | Start date of the period during which the resource has this skill. If there is no date, the skill was already acquired. | DD/MM/YYYY |
| ENDDATE (synonym: END\_DATE, DATE\_END) | Date (end) |  | I/E |  | End date of the period during which the resource has this skill. If there is no date, the skill is never lost. | DD/MM/YYYY |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |

## Appointment priority (TaskPriorities)

Priority of field workers per intervention type

**Identifier:** — · **Required:** PRIORITY\_RESOURCEID, PRIORITY\_TASK\_TYPEID, PRIORITYMANUALOPTIM, PRIORITYREALTIMEOPTIM, PRIORITYBATCHOPTIM

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| PRIORITY\_RESOURCEID | Ref. | Yes | I/E | HumanResource | Identifier of the resource whose assignment priorities must be updated for each intervention type group |  |
| PRIORITY\_TASK\_TYPEID (synonym: PRIORITY\_TASK\_TYPE\_ID) | Ref. | Yes | I/E | TaskType | Intervention type identifier |  |
| PRIORITYMANUALOPTIM | Boolean | Yes | I/E |  | Value to assign in manual placement of the appointment (0 or 1) | 1 |
| PRIORITYREALTIMEOPTIM | Integer | Yes | I/E |  | Value to assign in assisted real-time placement of the appointment (0 to 100. 0: the intervention types of this group cannot be performed, 100: all the intervention types of this group are the main missions of this resource) | 100 |
| PRIORITYBATCHOPTIM | Integer | Yes | I/E |  | Value to assign in automatic placement of the appointment (0 to 100. 0: the intervention types of this group cannot be performed, 100: all the intervention types of this group are the main missions of this resource) | 100 |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |

## Field worker priority (ResourcePriority)

Definition of assignment priorities based on the intervention group

**Identifier:** — · **Required:** PRIORITY\_RESOURCEID, PRIORITY\_TASK\_TYPE\_GROUPID, PRIORITYMANUALOPTIM, PRIORITYREALTIMEOPTIM, PRIORITYBATCHOPTIM

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| PRIORITY\_RESOURCEID | Ref. | Yes | I/E | HumanResource | Identifier of the resource whose assignment priorities must be updated for each intervention type group |  |
| PRIORITY\_TASK\_TYPE\_GROUPID (synonym: PRIORITY\_TASK\_TYPE\_GROUP\_ID) | Ref. | Yes | I/E | TaskTypeGroup | Intervention group identifier |  |
| PRIORITY\_TASK\_TYPEID (synonym: PRIORITY\_TASK\_TYPE\_ID) | Ref. |  | E | TaskType | Intervention type identifier |  |
| PRIORITYMANUALOPTIM | Boolean | Yes | I/E |  | Value to assign in manual placement of the appointment (0 or 1) | 1 |
| PRIORITYREALTIMEOPTIM | Integer | Yes | I/E |  | Value to assign in assisted real-time placement of the appointment (0 to 100. 0: the intervention types of this group cannot be performed, 100: all the intervention types of this group are the main missions of this resource) | 100 |
| PRIORITYBATCHOPTIM | Integer | Yes | I/E |  | Value to assign in automatic placement of the appointment (0 to 100. 0: the intervention types of this group cannot be performed, 100: all the intervention types of this group are the main missions of this resource) | 100 |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |

## Field worker work site (ResourceWorksite)

Secondary work agencies of the resource

**Identifier:** RESOURCEWORKSITEID · **Required:** RESOURCEID, SECONDARY\_WORKSITEID

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| RESOURCEID | Ref. | Yes | I/E | HumanResource | Resource identifier |  |
| SECONDARY\_WORKSITEID (synonym: SECONDARY\_WORKSITE\_ID) | Ref. | Yes | I/E | Worksite | Identifier of the attached agency where the resource works |  |
| STARTDATE (synonym: START\_DATE) | Date (start) |  | I/E |  | Start date of the period during which this resource works at this agency |  |
| ENDDATE (synonym: END\_DATE) | Date (end) |  | I/E |  | End date of the period during which this resource works at this agency |  |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |
| PREFERENCE | Integer |  | I/E |  | Preference level of the resource for this agency (0 to 100) | 100 |
| PERIODICITYTYPEID | Ref. |  | I/E | PeriodicityType | Identifier of a predefined periodicity type (for example every Monday, or one week out of three) that is applied to the work site assignment period | (identifier of a periodicitytype entity, defined by the user) |
| RESOURCEWORKSITEID | ID |  | I/E |  | Identifier of the assignment of the work site to the field worker |  |
| MERGEMODE | Integer |  | I/E |  | Merge mode for resource assignments to a site (0: Default, 1: Exclusive) | 0 ; default: 0 |
| LOCATIONUSEDFORUNV | Integer |  | I/E |  | Location used for the unavailability | 0=SECTOR\_LOCATION\_NOT\_USED\_UNV ,1=SECTOR\_LOCATION\_USED\_FOR\_UNV ; default: 0 |
| STARTTIME | Time |  | I/E |  | Enforcement start time of this resource for this agency | HH:MM |
| ENDTIME | Time |  | I/E |  | Enforcement end time of this resource for this agency | HH:MM |

## Field worker on-call duty sector (ResourceDutySector)

On-call duty sector for the field worker

**Identifier:** RESOURCEDUTYSECTORID · **Required:** RESOURCEID, DUTYSECTORID

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| RESOURCEID | Ref. | Yes | I/E | HumanResource | Resource identifier |  |
| DUTYSECTORID | Ref. | Yes | I/E | Worksite | Identifier of the root on-call duty sector the field worker works for |  |
| STARTDATE | Date (start) |  | I/E |  | Start date of the period during which this field worker works in this on-call duty sector |  |
| ENDDATE | Date (end) |  | I/E |  | End date of the period during which this field worker works in this on-call duty sector |  |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |
| LEVEL | Integer |  | I/E |  | Preference level of the field worker for this on-call duty sector (0 to 10) | 100 |
| PERIODICITYTYPEID | Ref. |  | I/E | PeriodicityType | Identifier of a predefined periodicity type (for example every Monday, or one week out of three) that is applied to the work site assignment period | (identifier of a periodicitytype entity, defined by the user) |
| RESOURCEDUTYSECTORID | ID |  | I/E |  | Identifier of the field worker / on-call duty sector assignment |  |
| MERGEMODE | Integer |  | I/E |  | Merge mode for resource assignments to a site (0: Default, 1: Exclusive) | 0 ; default: 0 |

## Field worker job profile (ResourceJobProfile)

Definition of the skills of resources

**Identifier:** — · **Required:** RESOURCEID, JOBID, STARTDATE, ENDDATE

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| RESOURCEID | Ref. | Yes | I/E | HumanResource | Identifier of the resource that has this skill | TECH\_001 |
| JOBID | Ref. | Yes | I/E | ResourceType | Resource type identifier | RESTYPE\_001 |
| STARTDATE (synonym: START\_DATE) | Date (start) | Yes | I/E |  | Start date of the period during which the resource has this skill. If there is no date, the skill was already acquired. | DD/MM/YYYY |
| ENDDATE (synonym: END\_DATE) | Date (end) | Yes | I/E |  | End date of the period during which the resource has this skill. If there is no date, the skill is never lost. | DD/MM/YYYY |
| STARTTIME | Time |  | I/E |  | Start time of application for this temporary job type (does not work in batch optimization engine mode) | HH:MM |
| ENDTIME | Time |  | I/E |  | End time of application for this temporary job type (does not work in batch optimization engine mode) | HH:MM |
| MERGEMODE | Integer |  | I/E |  | Code of the method used to handle conflicts between usual and temporary profiles. '0': replacement mode, the temporary profile the usual one, '1': Best mode, the tasks with the highest priorities are selected from both profiles | 1 ; default: 1 |
| CYCLEUNITLENGTH | Integer |  | I |  | Occurrence frequency | 1 |
| CYCLEUNIT | String |  | I |  | Frequency unit | 1: day 2: week 3: month |
| PERIODUNITLENGTH | Integer |  | I |  | Duration of the event | 1 |
| PERIODUNIT | String |  | I |  | Duration unit | 1: day 2: week 3: month |
| CYCLEDURINGUNITLENGTH | Integer |  | I |  | Period during which the event occurs | 4 |
| CYCLEDURINGUNIT | String |  | I |  | Period unit | 1: day 2: week 3: month |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |
| ADDRESS | Address |  | I/E |  | Starting postal address of the resource (street + street number) | 66 avenue du Maine |
| CITY | Address |  | I/E |  | City of the starting address of the resource | PARIS |
| CODEZONE | Address |  | I/E |  | Postcode of the starting address of the resource | 75014 |
| ADDRESSINFO | Address |  | I/E |  | Additional information for the starting address of the resource | 3ème étage, porte droite |
| COUNTRY | Address |  | I/E |  | ISO country code | FR, UK, DE, SP, CH etc. |
| X | X coord. |  | I/E |  | X coordinate of the starting point of the resource (from geocoding, projected on a map) | 258470.17 |
| Y | Y coord. |  | I/E |  | Y coordinate of the starting point of the resource (from geocoding, projected on a map) | 6247669.8 |
| XGEO | Longitude |  | I/E |  | Geographic longitude of the starting point of the resource (GPS position) | 2.32168 |
| YGEO | Latitude |  | I/E |  | Geographic latitude of the starting point of the resource (GPS position) | 48.83928 |
| XYNMEA | NMEA coord. |  | E |  | Geographic long/lat starting position of the resource (NMEA sentence used by some GPS devices) |  |
| INITIALINPUT | Address |  | E |  | Initial address (address + postcode + city) | 66 avenue du Maine 75014 PARIS |
| BUILDING | Address |  | I/E |  | Building name | Bat. A |
| DISTRICT | Address |  | I/E |  | Département (district) |  |
| GEOCODING\_SCORE | Geocoding |  | E |  | Geocoding score of the address between 0.0 and 1.0 | 0,855 |
| GEOCODING\_TYPE | Geocoding |  | E |  | Geocoding type of the address (1: municipality, 2: street, 3: approximate street number, 4: exact street number, 5: geo-positioned) | 4 |
| ADDRESS2 | Address |  | I/E |  | Return postal address of the resource (street + street number) | 66 avenue du Maine |
| CITY2 | Address |  | I/E |  | City of the return address of the resource | PARIS |
| CODEZONE2 | Address |  | I/E |  | Postcode of the return address of the resource | 75014 |
| ADDRESSINFO2 | Address |  | I/E |  | Additional information for the return address of the resource | 3ème étage, porte droite |
| COUNTRY2 | Address |  | I/E |  | ISO country code | FR, UK, DE, SP, CH etc. |
| X2 | X coord. |  | I/E |  | X coordinate of the return point of the resource (from geocoding, projected on a map) | 258470.17 |
| Y2 | Y coord. |  | I/E |  | Y coordinate of the return point of the resource (from geocoding, projected on a map) | 6247669.8 |
| XGEO2 | Longitude |  | I/E |  | Geographic longitude of the return point of the resource (GPS position) | 2.32168 |
| YGEO2 | Latitude |  | I/E |  | Geographic latitude of the return point of the resource (GPS position) | 48.83928 |
| XYNMEA2 | NMEA coord. |  | E |  | Geographic long/lat return position of the resource (NMEA sentence used by some GPS devices) |  |
| INITIALINPUT2 | Address |  | E |  | Initial address (address + postcode + city) | 66 avenue du Maine 75014 PARIS |
| BUILDING2 | Address |  | I/E |  | Building name | Bat. A |
| DISTRICT2 | Address |  | I/E |  | Département (district) |  |
| GEOCODING\_SCORE2 | Geocoding |  | E |  | Geocoding score of the address between 0.0 and 1.0 | 0,855 |
| GEOCODING\_TYPE2 | Geocoding |  | E |  | Geocoding type of the address (1: municipality, 2: street, 3: approximate street number, 4: exact street number, 5: geo-positioned) | 4 |
| NAME | String |  | I/E |  | Profile name |  |
| DESCRIPTION | String |  | I/E |  | Description |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| FILLER1 … FILLER5 | Text |  | I/E |  | Free data field of type text (alphanumeric) (series of 5 fields) |  |
| QUANTITY1 … QUANTITY5 | Real |  | I/E |  | Free data field of type number (real) (series of 5 fields) | -100.50 |
| LOGICAL1 … LOGICAL5 | Boolean |  | I/E |  | Free data field of type yes/no (Boolean) 1/0 or O/N or true/false (series of 5 fields) | 1 |
| DATE1 … DATE5 | Date |  | I/E |  | Free data field of type Date (series of 5 fields) | 16/01/2012 |
| DATETIME1 … DATETIME5 | Date-time |  | I/E |  | Free data field of type Date/Time (same date as DATE1) (series of 5 fields) | 2012/01/16 08:00 |
| OPTIONALRESOURCEJOBPROFILEID | String |  | I/E |  | Identifier of the field worker job profile assignment. This identifier is optional. In general, the job profile is unique for a given day. Identifying the assignment can be useful when overlaps are tolerated, for example when mergemode is 1 (best) | TECH\_001\_RESTYPE\_001\_01\_01\_2016 |

<!-- REVIEW: in ResourceJobProfile, the entity description ("Definition of the skills of resources") and the STARTDATE/ENDDATE descriptions ("has this skill") look copied from ResourceQualification; the MERGEMODE description lacks a verb in the French source ("le profil temporaire celui habituel", translated literally as "the temporary profile the usual one"); the French date format placeholder JJ/MM/AAAA is rendered as DD/MM/YYYY. -->

## Crew (Crew)

Definition of the crew entity

**Identifier:** CREWID · **Required:** CREWID, LEADERID

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| CREWID | ID | Yes | I/E |  | Crew identifier | PRD001 |
| CREWNAME | String |  | I/E |  | Name of the crew |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| DESCRIPTION | String |  | I/E |  | Description |  |
| BEHAVIOR | String |  | I/E |  | Behavior |  |
| STARTDATE | Date (start) |  | I/E |  | Start date of the closure period | 2012/08/0 |
| ENDDATE | Date (end) |  | I/E |  | End date of the closure period | 15/08/2012 |
| TIMEBEGIN | Time |  | I/E |  | Start time of the closure period | 08:00 |
| TIMEEND | Time |  | I/E |  | End time of the closure period | 18:00 |
| LEADERID | Ref. | Yes | I/E | HumanResource | Leader identifier | HR01 |
| FIRSTMEMBERID | Ref. |  | I/E | HumanResource | Identifier of the first member | HR02 |
| SECONDMEMBERID | Ref. |  | I/E | HumanResource | Identifier of the second member | HR03 |
| ACTIVE | Boolean |  | I/E | HumanResource | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1 ; default: 1 |
| ACTION | String |  | I/E |  | Action verb to delete the record | DELETE |

<!-- REVIEW: in Crew, the STARTDATE example "2012/08/0" is incomplete in the French source and kept as is; the ACTIVE field lists a reference (HumanResource) that looks unintended. -->

## User perimeter (UserPerimeter)

User perimeter

**Identifier:** — · **Required:** PERIMETER\_USERID

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| PERIMETER\_USERID | Ref. | Yes | I/E | HumanResource | Resource identifier |  |
| PERIMETER\_WORKSITEID | Ref. |  | I/E | Worksite | Perimeter for a work site | WS001 |
| PERIMETER\_TEAMID | Ref. |  | I/E | Team | Perimeter for a team |  |
| PERIMETER\_AREAID | Ref. |  | I/E | Area | Perimeter for a region | REG01 |
| PERIMETER\_DUTYSECTORID | Ref. |  | I/E | DutySector | Perimeter of the dutysector |  |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |

## User preference (UserPreference)

Definition of the user preference entity

**Identifier:** — · **Required:** PREFERENCENAME, PREFERENCEVALUE

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| USERID | Ref. |  | I/E |  | User identifier | user\_01 |
| WORKSITEID | Ref. |  | I/E |  | User preference for a work site | W001 |
| TEAMID | Ref. |  | I/E |  | User preference for a team | T\_01 |
| AREAID | Ref. |  | I/E |  | User preference for a region | AREA\_01 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| PREFERENCENAME | String | Yes | I/E |  | Name of the preference |  |
| PREFERENCEVALUE | String | Yes | I/E |  | Value of the preference |  |

Previous: [Activity and skills](exchange-model-activity-and-skills.md)
Next: [Calendars, unavailabilities, and on-call duties](exchange-model-calendars-unavailabilities-and-on-call.md)

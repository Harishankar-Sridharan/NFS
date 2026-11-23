---
description: "Exchange model reference: entities and fields of the Customers domain."
---

# Customers

## Requester (Orderer)

Definition of a requester (several customer sites can be linked to the same requester).

**Identifier:** ORDERERID · **Required:** ORDERERID, ORDERERNAME

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| ORDERERID | ID | Yes | I/E |  | Requester identifier (grouping of sites/customers) | COM\_001 |
| ORDERERNAME | String | Yes | I/E |  | Name of the requester as it appears to the user |  |
| CUSTOMERS | Ref. list |  | E | Customer | List of customers for which this requester can schedule appointments. | CUST\_001; CUST\_002 |
| ADDRESS | Address |  | I/E |  | Postal address of the requester (street + street number) | 66 avenue du Maine |
| CITY | Address |  | I/E |  | City of the requester's address | PARIS |
| CODEZONE | Address |  | I/E |  | Postcode of the requester's address | 75014 |
| ADDRESSINFO | Address |  | I/E |  | Additional address information for the requester | 3ème étage, porte droite |
| COUNTRY | Address |  | I/E |  | ISO country code | FR, UK, DE, SP, CH etc |
| X | X coord. |  | I/E |  | X coordinate of the requester (from geocoding, projected on a map) | 258470.17 |
| Y | Y coord. |  | I/E |  | Y coordinate of the requester (from geocoding, projected on a map) | 6247669.8 |
| XGEO | Longitude |  | I/E |  | Geographic longitude of the requester (GPS position) | 2.32168 |
| YGEO | Latitude |  | I/E |  | Geographic latitude of the requester (GPS position) | 48.83928 |
| XYNMEA | NMEA coord. |  | E |  | Geographic longitude/latitude position of the requester (NMEA sentence used by some GPS devices) |  |
| PRIORITY | Integer |  | I/E |  | Priority given to this requester/site (between 0 and 100). The value 0 means "not defined" and is equivalent to the average value 50. This priority can be passed down to the appointments that take place at this requester/site. | 0 · default 0 |
| ACTIVE | Boolean |  | I/E |  | Activation (1) / Deactivation of the requester (0) | 1 |
| DESCRIPTION | String |  | I/E |  | Comment describing this requester |  |
| LEGALSTATUS | String |  | I/E |  | Code describing the economic status of this requester |  |
| DUNSNUMBER | String |  | I/E |  | Code describing the economic activity of this requester |  |
| GEOCODING\_TYPE | Geocoding |  | E |  | Geocoding type of the address (1: city, 2: street, 3: approximate street number, 4: exact street number, 5: geo-positioned) | 4 |
| GEOCODING\_SCORE | Geocoding |  | E |  | Geocoding score of the address, between 0.0 and 1.0 | 0.855 |
| BUILDING | Address |  | I/E |  | Building name | Bat. A |
| INITIALINPUT | Address |  | E |  | Initial address (address + postcode + city) | 66 avenue du Maine 75014 PARIS |
| DISTRICT | Address |  | I/E |  | Department |  |
| FILLER1 … FILLER5 | Text |  | I/E |  | Free text data field (alphanumeric) (series of 5 fields) |  |
| QUANTITY1 … QUANTITY5 | Real |  | I/E |  | Free numeric data field (real) (series of 5 fields) | -100.50 |
| LOGICAL1 … LOGICAL5 | Boolean |  | I/E |  | Free yes/no data field (Boolean) 1/0 or O/N or true/false (series of 5 fields) | 1 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| REQUIREDRESOURCES | Ref. list |  | I/E | Human resource | List of required (priority) resources to perform the appointment. Resource in charge of the site, or salesperson assigned to this customer | TECH\_001;TECH\_002 |
| REFUSEDRESOURCES | Ref. list |  | I/E | Human resource | List of resources that are not allowed to perform the appointment | TECH\_001;TECH\_002 |
| WISHEDRESOURCES | Ref. list |  | I/E | Human resource | List of preferred resources (if the priority resources are unavailable) to perform the appointment. Fallback resource for the site, or backup salesperson assigned to this customer (refers to humanresource.humanresourceid) | TECH\_001;TECH\_002 |
| EMAIL | String |  | I/E |  | Email of this site/customer |  |
| PHONE | String |  | I/E |  | Phone number of this site/customer |  |

## Customer type (CustomerType)

Definition of the customer type.

**Identifier:** CUSTOMERTYPEID · **Required:** CUSTOMERTYPEID, CUSTOMERTYPENAME

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| CUSTOMERTYPEID (synonym: CUSTOMER\_TYPE\_ID) | ID | Yes | I/E |  | Identifier of the site/customer type | TC001, TC002, TC\_ENTREPRISE, TC\_PARTICULIER, STANDARD, VIP etc |
| CUSTOMERTYPENAME (synonym: CUSTOMER\_TYPE\_NAME) | String | Yes | I/E |  | Name of the site/customer type as it appears to the user | BOULANGERIE, RESTAURANT, ENTREPRISE, PARTICULIER, STANDARD, VIP etc |
| DESCRIPTION (synonym: CUSTOMER\_TYPE\_DESCRIPTION) | String |  | I/E |  | Comment describing this site/customer type | TC001:Boulangerie, TC002:Restaurant, TC\_ENTREPRISE:ENTREPRISE etc |
| AREAID | Ref. |  | I/E | Region | Region for which this customer type is exclusively defined (if filled in) | REG\_001 |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer type (0,"N",false) | 1 · default 1 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| DEPRECATEDID | Ref. |  | I | Customer type | Used to replace one customer type reference with another (when a key changes in the external reference data) | CT\_001 |

## Customer kind (CustomerKind)

Definition of the customer kind.

**Identifier:** CUSTOMERKINDID · **Required:** CUSTOMERKINDID, CUSTOMERKINDNAME

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| CUSTOMERKINDID | ID | Yes | I/E |  | Identifier of the site/customer kind | CK001, CK002 |
| CUSTOMERKINDNAME | String | Yes | I/E |  | Name of the site/customer kind as it appears to the user | GOLD, SILVER, BRONZE etc. |
| DESCRIPTION | String |  | I/E |  | Comment describing this site/customer kind |  |
| AREAID | Ref. |  | I/E | Region | Region for which this customer kind is exclusively defined (if filled in) | REG\_001 |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer kind (0,"N",false) | 1 · default 1 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| DEPRECATEDID | Ref. |  | I | Customer kind | Used to replace one customer type reference with another (when a key changes in the external reference data) | CKT\_001 |

<!-- REVIEW: DEPRECATEDID of CustomerKind says "customer type reference" in the source (probably copied from CustomerType); kept as is. -->

## Customer (Customer)

Definition of customers or sites.

**Identifier:** CUSTOMERID · **Required:** CUSTOMERID, CUSTOMERNAME

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| CUSTOMERID | ID | Yes | I/E |  | Identifier of the site/customer in the company's information system | CLI\_001 |
| CUSTOMERNAME | String | Yes | I/E |  | Name of the site/customer |  |
| CUSTOMERTYPEID (synonym: CUSTOMERTYPE) | Ref. |  | I/E | Customer type | Site/customer typology. Refers to customertype.customer\_type\_id | Boulangerie, Restaurant, Hôtel, Usine, etc |
| ADDRESS | Address |  | I/E |  | Postal address of the site/customer (street + street number) | 66 avenue du Maine |
| CITY | Address |  | I/E |  | City of the site/customer's address | PARIS |
| CODEZONE | Address |  | I/E |  | Postcode of the site/customer's address | 75014 |
| ADDRESSINFO | Address |  | I/E |  | Additional address information for the site/customer | 3ème étage, porte droite |
| COUNTRY | Address |  | I/E |  | ISO country code | FR, UK, DE, SP, CH etc |
| X | X coord. |  | I/E |  | X coordinate of the site/customer (from geocoding, projected on a map) | 258470.17 |
| Y | Y coord. |  | I/E |  | Y coordinate of the site/customer (from geocoding, projected on a map) | 6247669.8 |
| XGEO | Longitude |  | I/E |  | Geographic longitude of the site/customer (GPS position) | 2.32168 |
| YGEO | Latitude |  | I/E |  | Geographic latitude of the site/customer (GPS position) | 48.83928 |
| REQUIREDRESOURCES | Ref. list |  | I/E | Human resource | List of required (priority) resources to perform the appointment. Resource in charge of the site, or salesperson assigned to this customer | TECH\_001;TECH\_002 |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1 · default 1 |
| PRIORITY | Integer |  | I/E |  | Priority given to this site/customer (between 0 and 100). The value 0 means "not defined" and is equivalent to the average value 50. This priority can be passed down to the appointments that take place at this site/customer. | 0 · default 0 |
| LASTVISITDATE | Date |  | I/E |  | Date of the last visit performed | 08/01/2012 |
| NEXTVISITMINBEGINDATE | Date |  | I/E |  | Date of the next recurring visit generation | 16/01/2012 |
| TIMEBETWEENVISIT | Integer |  | I/E |  | Interval between 2 recurring visits | 1 |
| TIMEBETWEENVISITUNIT | Integer |  | I/E |  | Unit of the interval between 2 recurring visits (1: day, 2: week, 3: month) | 2 |
| FILLER1 … FILLER5 | Text |  | I/E |  | Free text data field (alphanumeric) (series of 5 fields) |  |
| AREAID | Ref. |  | I/E | Region | Region the site/customer belongs to | REG\_001 |
| CONTACTLASTNAME | String |  | I/E |  | Name of the main contact managing this site/customer |  |
| CONTACTFIRSTNAME | String |  | I/E |  | Name of the main contact managing this site/customer |  |
| CONTACTWORKPHONE | String |  | I/E |  | Landline number to reach the main contact of this site/customer at the site |  |
| CONTACTHOMEPHONE | String |  | I/E |  | Landline number to reach the main contact of this site/customer at home |  |
| CONTACTCELLULARPHONE | String |  | I/E |  | Mobile number to reach the main contact of this site/customer |  |
| CONTACTWORKEMAIL | String |  | I/E |  | Email address to reach the main contact of this site/customer at the site |  |
| CONTACTHOMEMAIL | String |  | I/E |  | Email address to reach the main contact of this site/customer at home |  |
| CONTACTTITLE | String |  | I/E |  | Title of the main contact of this site/customer (Mr., Mrs., Dr) |  |
| CONTACTPOST | String |  | I/E |  | Name of the position held by the main contact of this site/customer |  |
| CONTACTID | Ref. |  | I/E | Contact | Contact managing this site/customer |  |
| CONTACTWORKFAX | String |  | I/E |  | Office fax number to reach the main contact of the customer/site |  |
| CONTACTHOMEFAX | String |  | I/E |  | Home fax number to reach the main contact of the customer/site |  |
| QUANTITY1 … QUANTITY5 | Real |  | I/E |  | Free numeric data field (real) (series of 5 fields) | -100.50 |
| CUSTOMERPHONE | String |  | I/E |  | Default phone number (switchboard) to reach this site/customer |  |
| DAY1BEGINTIME … DAY7BEGINTIME | Time |  | I/E |  | Opening time of the site/customer on day n (morning; 1 = Monday … 7 = Sunday) (HH:MM / 00:00 if closed) (series of 7 fields) | 09:00 |
| DAY1ENDTIME … DAY7ENDTIME | Time |  | I/E |  | Closing time of the site/customer on day n (evening; 1 = Monday … 7 = Sunday) (HH:MM / 00:00 if closed) (series of 7 fields) | 18:30 |
| DAY1BEGINLUNCHPERIOD … DAY7BEGINLUNCHPERIOD | Time |  | I/E |  | Closing time of the site/customer on day n (midday; 1 = Monday … 7 = Sunday) (HH:MM / 00:00 if closed) (series of 7 fields) | 13:00 |
| DAY1ENDLUNCHPERIOD … DAY7ENDLUNCHPERIOD | Time |  | I/E |  | Opening time of the site/customer on day n (afternoon; 1 = Monday … 7 = Sunday) (HH:MM / 00:00 if closed) (series of 7 fields) | 14:00 |
| DAYBEGINTIME | Time |  | I |  | Default opening time of the site/customer for all days of the week (HH:MM / 00:00 if closed) | 09:00 |
| DAYENDTIME | Time |  | I |  | Default closing time of the site/customer for all days of the week (HH:MM / 00:00 if closed) | 18:30 |
| DAYBEGINLUNCHPERIOD | Time |  | I |  | Default closing time of the site/customer for all middays of the week (HH:MM / 00:00 if closed) | 13:00 |
| DAYENDLUNCHPERIOD | Time |  | I |  | Default opening time of the site/customer for all afternoons of the week (HH:MM / 00:00 if closed) | 14:00 |
| REFUSEDRESOURCES | Ref. list |  | I/E | Human resource | List of resources that are not allowed to perform the appointment | TECH\_001;TECH\_002 |
| FAVORITEDAYS (synonym: FAVORITEDAY) | String |  | I/E |  | List of the favorite days for visiting this site/customer (1: Monday, 2: Tuesday, 3: Wednesday...) | 1, 3, 5 |
| DEPRECATEDID (synonym: DEPRECATED\_CUSTOMERID) | Ref. |  | I | Customer | Used to replace one customer reference with another (when a key changes in the external reference data) | CUST001 |
| WISHEDRESOURCES | Ref. list |  | I/E | Human resource | List of preferred resources (if the priority resources are unavailable) to perform the appointment. Fallback resource for the site, or backup salesperson assigned to this customer | TECH\_001;TECH\_002 |
| ORDERERID | Ref. |  | I/E | Requester | Requester managing this site/customer |  |
| ORDERERNAME | String |  | I/E |  | Name of the requester managing this site/customer as it appears to the user |  |
| CHAINCONSTRAINTNAME | String |  | I/E |  | Identifier and name of the constraint chain as it appears to the user | CCT\_001 |
| CHAINCONSTRAINTMINDELAY | Integer |  | I/E |  | Minimum interval between 2 visits that must take place at this site/customer (-1: not defined, 0: the same day, 1: the next day, 2: the day after the next...) |  |
| CHAINCONSTRAINTMAXDELAY | Integer |  | I/E |  | Maximum interval between 2 visits that must take place at this site/customer (-1: not defined, 0: the same day, 1: 1 day apart at most, 2: 2 days apart at most...) |  |
| CHAINCONSTRAINTKIND | String |  | I/E |  | Type of the constraint chain. These types are predefined in Nomadia Field Service (0: undefined, 1: spacing, 2: same resource, 4: indivisible, 8: maximum spacing relative to the first, 16: minimum spacing relative to the first, 14: circuit, 1030 Stapling, 2048 uniform spacing... see the dedicated documentation page for a complete list) |  |
| VISITBYPERIODFREQUENCY | Integer |  | I/E |  | Number of visits to place over the recurrence period | 1 |
| DEFAULTPROJECT\_TASKTYPEID (synonym: DEFAULTPROJECT\_TASKTYPE) | Ref. |  | I/E | Intervention type | Intervention type associated with the project managed by default at this site/customer | TT\_001 |
| DEFAULTPROJECT\_DURATION | Duration |  | I/E |  | Default duration of the appointment associated with the project managed by default at this site/customer (duration in minutes specific to this site/customer, used when recurring visits are generated automatically for this site/customer) | 90 |
| XYNMEA | NMEA coord. |  | E |  | Geographic longitude/latitude position of the requester (NMEA sentence used by some GPS devices) |  |
| AUTHORIZATIONS | Ref. list |  | I/E | Authorization | List of authorizations required to enter this site/customer | HAB\_01;HAB\_02 |
| GEOCODING\_TYPE | Geocoding |  | E |  | Geocoding type of the address (1: city, 2: street, 3: approximate street number, 4: exact street number, 5: geo-positioned) | 4 |
| GEOCODING\_SCORE | Geocoding |  | E |  | Geocoding score of the address, between 0.0 and 1.0 | 0.855 |
| LOGICAL1 … LOGICAL5 | Boolean |  | I/E |  | Free yes/no data field (Boolean) 1/0 or O/N or true/false (series of 5 fields) | 1 |
| WORKSITEID | Ref. |  | I/E | Work site | Agency the site/customer belongs to. Can be used as an alternative to the sector, because the sector is a subclass of the work site. However, if the customer is linked to a sector whose parent work site is the imported work site, the current assignment to the child of the work site remains unchanged | WKS\_001 |
| NEXTVISITEXPECTEDDATE | Date |  | I |  | Date of the next expected visit at this site/customer, already agreed with the customer | 15/01/1012 |
| NEXTVISITDATE | Date |  | E |  | Date of the next scheduled visit at this site/customer | 15/01/1012 |
| NEXTVISITEXPECTEDTIME | Time |  | I |  | Time part of the date of the next visit at this site/customer. The field is ignored if nextvisitexpecteddate is not provided | 10:00 |
| EXTRAFILLER1 … EXTRAFILLER50 | Text |  | I/E |  | Free text data field (alphanumeric) (series of 50 fields) |  |
| EXTRAQUANTITY1 … EXTRAQUANTITY15 | Real |  | I/E |  | Free numeric data field (real) (series of 15 fields) | -100.50 |
| EXTRALOGICAL1 … EXTRALOGICAL15 | Boolean |  | I/E |  | Free yes/no data field (Boolean) 1/0 or O/N or true/false (series of 15 fields) | 1 |
| BUILDING | Address |  | I/E |  | Building name | Bat. A |
| INITIALINPUT | Address |  | E |  | Initial address (address + postcode + city) | 66 avenue du Maine 75014 PARIS |
| DISTRICT | Address |  | I/E |  | Department |  |
| TURNOVER | String |  | I/E |  | Target value | 27 |
| EXTRADATE1 … EXTRADATE15 | Date |  | I/E |  | Free Date data field (series of 15 fields) | 16/01/2012 |
| EXTRADATETIME1 … EXTRADATETIME15 | Date-time |  | I/E |  | Free Date/Time data field (same date as EXTRADATE1) (series of 15 fields) | 2012/01/16 08:00 |
| NEXTSCHEDULEDVISITREFERENCE | Text |  | I/E |  | Reference of the next visit | 16/01/2012 |
| NEXTSCHEDULEDVISITDATE | Date |  | I/E |  | Date of the next visit |  |
| NEXTSCHEDULEDVISITSTATUS | Integer |  | I/E |  | Status of the next visit |  |
| ACTIVATESTARTDATE | Date (start) |  | I/E |  | Activity start date | 16/01/2012 |
| ACTIVATEENDDATE | Date (end) |  | I/E |  | Activity end date | 2012/12/16 |
| ACCESSTIMEENTRY | Duration |  | I/E |  | Access time entry | 10 |
| ACCESSTIMEEXIT | Duration |  | I/E |  | Time to exit | 20 |
| FLOOR | Integer |  | I/E |  | Floor | 2ème |
| WITHOUTELEVATOR | Boolean |  | I/E |  | Access with/without elevator | Yes/no type (Boolean) 1/0 or O/N or true/false |
| FOCUS | Boolean |  | I/E |  | Focus | Yes/no type (Boolean) 1/0 or O/N or true/false |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| PROJECTS | Ref. list |  | I/E | Project | List of projects | PRJ1,PRJ2 |
| CUSTOMERKINDID | Ref. |  | I/E | Customer kind | Customer/site kind. Refers to customerkind.customerkindid | Gold |
| DESCRIPTION | String |  | I/E |  | Comment describing this customer |  |
| EMAIL | String |  | I/E |  | Email of this site/customer |  |
| DEFAULTPROJECT\_MANPOWER | Integer |  | I/E |  | Number of resources associated with the project executed by default at this site/customer | 1 · default 1 |
| ACTION | String |  | I/E |  | Action verb to delete the record | DELETE |
| SECTORID | Ref. |  | I/E | Sector | Sector the customer/site is attached to. Can be used as an alternative to the work site, because the sector is a subclass of the work site | SEC\_001 |
| DUTYSECTORS | Ref. list |  | I/E | DutySector | List of on-call duty sectors this customer/site is attached to | DS\_001; DS\_002 |
| DUTYCONTRACT | Boolean |  | I/E |  | Is contract duty? | Yes/no type (Boolean) 1/0 or O/N or true/false |
| AVAILABLECHARGINGPLUGS | String |  | I/E |  | Available charging plugs | LEVEL0,LEVEL1,LEVEL2,LEVEL3,LEVEL4,LEVEL5 |
| CHARGINGABILITIESCOMMENT | String |  | I/E |  | Comments on charging capabilities |  |
| CLOSESTCHARGINGSTATIONID | String |  | I/E |  | ID of the closest charging station |  |
| NEARBYSTATIONSCHARGINGPLUGS | String |  | I/E |  | Charging stations nearby | LEVEL0,LEVEL1,LEVEL2,LEVEL3,LEVEL4,LEVEL5 |
| AGENCYID | Ref. |  | I/E | Work site | Agency this customer/site belongs to (refers to worksite.worksiteid). | AG\_001 |
| SUPPORTRESOURCE | Ref. |  | I/E | Human resource | Identifier of the resource designated for customer support | TECH\_001 |
| CUSTOMERFIRSTNAME | String |  | I/E |  | First name of the customer when it is a person (customerName is then used as the last name) |  |
| CUSTOMERTITLE | String |  | I/E |  | Title of the customer when it is a person |  |

<!-- REVIEW: In the Customer table, CONTACTFIRSTNAME has the same description as CONTACTLASTNAME ("Name of the main contact") in the source; kept as is. -->
<!-- REVIEW: In the Customer table, the lunch fields (DAY1BEGINLUNCHPERIOD, DAYBEGINLUNCHPERIOD, DAY1ENDLUNCHPERIOD, DAYENDLUNCHPERIOD) describe the begin field as a closing time and the end field as an opening time; kept as in the source. -->
<!-- REVIEW: In the Customer table, XYNMEA mentions "requester" (copied from Requester); the examples of NEXTVISITEXPECTEDDATE and NEXTVISITDATE show the year 1012, and ACTIVATEENDDATE uses another date format; kept as in the source. -->
<!-- REVIEW: In the Customer table, FLOOR is typed Integer but its example is "2ème"; DUTYCONTRACT description is already in English in the source ("Is contract duty?"); TURNOVER is typed String with the description "Target value". Kept as in the source. -->

## Contact (Contact)

Definition of a person to contact for a site/customer.

**Identifier:** CONTACTID · **Required:** CONTACTID, CUSTOMERID, CONTACTLASTNAME, ISMAIN

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| CONTACTID | ID | Yes | I/E |  | Identifier of a contact of a site/customer | CON\_001 |
| CUSTOMERID | Ref. | Yes | I/E | Customer | Identifier of the site/customer for which this contact is declared | CLI\_001 |
| CONTACTFIRSTNAME | String |  | I/E |  | First name of the contact | Pierre |
| CONTACTLASTNAME | String | Yes | I/E |  | Last name of the contact | MARTIN |
| ISMAIN | Boolean | Yes | I/E |  | Main contact at this site/customer (1/Y/O: yes, 0/N: no) | 1 |
| CONTACTWORKPHONE | String |  | I/E |  | Phone number of the contact (work) | 0101010101 |
| CONTACTHOMEPHONE | String |  | I/E |  | Phone number of the contact (personal) | 0101010102 |
| CONTACTCELLULARPHONE | String |  | I/E |  | Phone number of the contact (mobile) | 0606060606 |
| CONTACTWORKEMAIL | String |  | I/E |  | Email of the contact (work) | pierre.martin@societe.com |
| CONTACTHOMEMAIL | String |  | I/E |  | Email of the contact (personal) | pierre@martin.fr |
| CONTACTTITLE | String |  | I/E |  | Title of the contact (Mr./Mrs./Dr...) | M. |
| CONTACTPOST | String |  | I/E |  | Position held by this contact | Gardien |
| DESCRIPTION | String |  | I/E |  | Description of the contact |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| CONTACTWORKFAX | String |  | I/E |  | Office fax (work) | 0101010101 |
| CONTACTHOMEFAX | String |  | I/E |  | Home fax (personal) | 0101010101 |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |

## Customer workday (CustomerWorkday)

Definition of the days worked for a customer.

**Identifier:** — · **Required:** CUSTOMERID, DAYOFWEEK

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| CUSTOMERID | Ref. | Yes | I/E | Customer | Customer ID | CUST1 |
| DAYOFWEEK | String | Yes | I/E |  | Day of the week | 1 or 2 or MONDAY or TUESDAY |
| TIMEBEGIN | Time |  | I/E |  | Opening hours for the customer/site in the morning (HH:MM / 00:00 if closed) | 08:00 |
| TIMEEND | Time |  | I/E |  | Closing hours for the customer/site in the evening (HH:MM / 00:00 if closed) | 18:00 |
| LUNCHBEGIN | Time |  | I/E |  | Closing hours for the customer/site at midday (HH:MM / 00:00 if closed) | 12:30 |
| LUNCHEND | Time |  | I/E |  | Opening hours for the customer/site at midday (HH:MM / 00:00 if closed) | 13:30 |
| LUNCHDURATION | Integer |  | I/E |  | Meal duration | 60 |
| WEEKNUMBER | Integer |  | I/E |  | Week number | 1 |
| ACTION | String |  | I/E |  | Action verb to delete the record |  |

## Closing period (ClosingPeriod)

Definition of a closing period of a site/customer (closed in August, for example).

**Identifier:** CLOSINGPERIODID · **Required:** CLOSINGPERIODID, STARTDATE, ENDDATE

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| CUSTOMERID | Ref. |  | I/E | Customer | Identifier of the site/customer for which this closing period is declared. Either the customer or the project ID must be provided | CLI\_001 |
| CLOSINGPERIODID | ID | Yes | I/E |  | Identifier of a closing period of a site/customer | CLOSED\_CLI\_001\_01082012\_15082112 |
| STARTDATE | Date (start) | Yes | I/E |  | Start date of the closing period | 01/08/2012 |
| ENDDATE | Date (end) | Yes | I/E |  | End date of the closing period | 15/08/2012 |
| DESCRIPTION | String |  | I/E |  | Description of the closing period |  |
| TIMEBEGIN | Time |  | I/E |  | Start time of the closing period | 08:00 |
| TIMEEND | Time |  | I/E |  | End time of the closing period | 18:00 |
| TIMEEXTENT | String |  | I |  | Type of the daytime closing time ranges (can be a user-defined time range, such as "08:00-18:00", or one of the predefined types: <br/>DAY(1) From the end of the morning rest -> start of the evening rest (uses the opening schedule of the site/customer)<br/>MORNING(2) From the end of the morning rest -> start of the lunch rest (uses the opening schedule of the site/customer)<br/>AFTERNOON(3),EVENING(3) From the end of the lunch rest -> start of the evening rest (uses the opening schedule of the site/customer)<br/>MORNING\_EVENING(4) Creates 2 time ranges (Morning + Evening) (uses the opening schedule of the site/customer)<br>/FULLDAY(5),D(5) From 00:00 -> 23:59 <br/>FULLMORNING(6),AM(6) From 00:00 -> 12:00<br/>FULLEVENING(7),PM(7) From 12:00 -> 23:59 <br/>MULTIDAYS(8) creates a single date range from the end of the break of the first morning to the start of the break of the last evening (uses the opening schedule of the site/customer) | 1 |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| PROJECTID | Ref. |  | I/E | Project | Identifier of the project for which the closing period is declared. Either the customer or the project ID must be provided | PR\_001 |

<!-- REVIEW: In ClosingPeriod, the TIMEEXTENT cell contains a malformed HTML tag ("<br>/FULLDAY(5)") and a typo "site/clientl" in the source; the tag is kept as is. -->

## Project (Project)

Project.

**Identifier:** PROJECTID · **Required:** PROJECTID, CUSTOMERID

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| PROJECTID | ID | Yes | I/E |  | Project identifier | P001 |
| CUSTOMERID | Ref. | Yes | I/E | Customer | Customer ID | CUST01 |
| PERIODICITYUNIT | Integer |  | I/E |  | Periodicity unit |  |
| PERIODICITYLENGTH | Integer |  | I/E |  | Periodicity length |  |
| PERIODICITYFREQUENCY | Integer |  | I/E |  | Periodicityfrequency |  |
| DEFAULTTASKTYPEID | Ref. |  | I/E | Intervention type | Intervention type associated with the project managed by default at this site/customer | TT\_001 |
| DURATION | Duration |  | I/E |  | Default duration of the appointment associated with the project managed by default at this site/customer (duration in minutes specific to this site/customer, used when recurring visits are generated automatically for this site/customer) | 45 |
| FAVORITEDAYS | String |  | I/E |  | Favoritedays |  |
| DESCRIPTION | String |  | I/E |  | Description of the project |  |
| CHAINCONSTRAINTKIND | String |  | I/E |  | Type of the constraint chain. These types are predefined in Nomadia Field Service (0: undefined, 1: spacing, 2: same resource, 4: indivisible, 8: maximum spacing relative to the first, 16: minimum spacing relative to the first, 14: circuit) |  |
| CHAINCONSTRAINTMINDELAY | Real |  | I/E |  | Minimum interval between 2 visits that must take place at this site/customer (-1: not defined, 0: the same day, 1: the next day, 2: the day after the next...) |  |
| CHAINCONSTRAINTMAXDELAY | Real |  | I/E |  | Maximum interval between 2 visits that must take place at this site/customer (-1: not defined, 0: the same day, 1: 1 day apart at most, 2: 2 days apart at most...) |  |
| CHAINCONSTRAINTNAME | String |  | I/E |  | Identifier and name of the constraint chain as it appears to the user | CCT\_001 |
| STARTDATE | Date (start) |  | I/E |  | Start date |  |
| ENDDATE | Date (end) |  | I/E |  | End date |  |
| EXTRAFILLER1 … EXTRAFILLER15 | Text |  | I/E |  | Free text data field (alphanumeric) (series of 15 fields) |  |
| EXTRAQUANTITY1 … EXTRAQUANTITY15 | Real |  | I/E |  | Free numeric data field (real) (series of 15 fields) | -100.50 |
| EXTRALOGICAL1 … EXTRALOGICAL15 | Boolean |  | I/E |  | Free yes/no data field (Boolean) 1/0 or O/N or true/false (series of 15 fields) | 1 |
| EXTRADATE1 … EXTRADATE15 | Date |  | I/E |  | Free Date data field (series of 15 fields) | 16/01/2012 |
| EXTRADATETIME1 … EXTRADATETIME15 | Date-time |  | I/E |  | Free Date/Time data field (same date as EXTRADATE1) (series of 15 fields) | 2012/01/16 08:00 |
| DAY1 … DAY7 | String |  | I/E |  | (series of 28 fields) |  |
| DAYBEGINTIME | Time |  | I |  | Default opening time of the project for all days of the week (HH:MM / 00:00 if closed) | 09:00 |
| DAYENDTIME | Time |  | I |  | Default closing time of the project for all days of the week (HH:MM / 00:00 if closed) | 18:30 |
| DAYBEGINLUNCHPERIOD | Time |  | I |  | Closing time of the project at midday for all days of the week (HH:MM / 00:00 if closed) | 13:00 |
| DAYENDLUNCHPERIOD | Time |  | I |  | Opening time of the project in the afternoon for all days of the week (HH:MM / 00:00 if closed) | 14:00 |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1 · default 1 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| DEFAULT | Boolean |  | I/E |  | Set the project as the default project | 1,0,vrai,faux · default: faux |
| CLOSINGS | Ref. list |  | I/E | ClosingPeriod | List of closing period identifiers | CL001,CL002 |
| MANPOWER | Integer |  | I/E |  | Human resources requested | 1 · default 1 |
| PRODUCTID | Ref. |  | I/E | Product | Product identifier | PRD01 |
| SUPPLYID | Ref. |  | I/E | Supply | Equipment identifier | SUP01 |
| LASTVISITDATE | Date |  | I/E |  | Date of the last visit performed | 08/01/2012 |
| NEXTVISITMINBEGINDATE | Date |  | I/E |  | Date of the next recurring visit generation | 16/01/2012 |
| REQUIREDRESOURCES | Ref. list |  | I/E | Human resource | List of required (priority) resources to perform the appointment. Resource in charge of the site, or salesperson assigned to this project | TECH\_001;TECH\_002 |
| REFUSEDRESOURCES | Ref. list |  | I/E | Human resource | List of resources that are not allowed to perform the appointment | TECH\_001;TECH\_002 |
| WISHEDRESOURCES | Ref. list |  | I/E | Human resource | List of preferred resources (if the priority resources are unavailable) to perform the appointment. Fallback resource for the site, or backup salesperson assigned to this project | TECH\_001;TECH\_002 |
| PRIORITY | Integer |  | I/E |  | Priority applied to the appointments generated for this project (between 0 and 100). A value of 0 represents an undefined priority, equivalent to an average priority of 50. An empty string resets the priority to null, so that the priority of the customer/site is used instead. | 0 · default 0 |
| PROJECTNAME | String |  | I/E |  | Project name | P001 |
| WORKSITEID | Ref. |  | I/E | Work site | Work site identifier | WS01 |
| PROJECTDETAILS | Ref. list |  | E | ProjectDetail | List of project details for this project <br/>(note: project detail export links are only possible when the project detail extrefs are unique | DETAIL1;DETAIL3;DETAIL8 |
| PROJECTDETAILCSVSET | CSV set |  | I/E |  | CSV set of project details (the CSVSET allows a CSV import of ProjectDetail; it must be delimited by a textDelimiter, each value containing a textDelimiter must be enclosed in a double textDelimiter, and each textDelimiter character present in a value must be escaped with 3 textDelimiters) | "PROJECTDETAILID;PROJECTID;FILLER1\r DETAIL\_001;PROJ\_001;Filler first detail\… |
| ACTION | String |  | I/E |  | CHANGE\_CUSTOMER = Moves the project to the given CUSTOMERID | CHANGE\_CUSTOMER,... |

<!-- REVIEW: In Project, the PROJECTDETAILS description has an unclosed parenthesis in the source; DAY1 … DAY7 says "series of 28 fields" with no further description; the PROJECTDETAILCSVSET example is truncated in the source. Kept as is. -->

## Project detail (ProjectDetail)

Definition of the details of a project.

**Identifier:** PROJECTDETAILID · **Required:** PROJECTDETAILID, PROJECTID, CUSTOMERID

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| PROJECTDETAILID | ID | Yes | I/E |  | Identifier of the details of a project | PTV\_001 |
| PROJECTID | Ref. | Yes | I/E | Project | Project identifier | PTV\_001 |
| CUSTOMERID | Ref. | Yes | I/E | Customer | Customer ID | CUST01 |
| FILLER1 … FILLER15 | Text |  | I/E |  | Free text data field (alphanumeric) (series of 15 fields) |  |
| QUANTITY1 … QUANTITY15 | Real |  | I/E |  | Free numeric data field (real) (series of 15 fields) | -100.50 |
| LOGICAL1 … LOGICAL15 | Boolean |  | I/E |  | Free yes/no data field (Boolean) 1/0 or O/N or true/false (series of 15 fields) | 1 |
| DATE1 … DATE15 | Date |  | I/E |  | Free Date data field (series of 15 fields) | 16/01/2012 |
| DATETIME1 … DATETIME15 | Date-time |  | I/E |  | Free Date/Time data field (same date as DATE1) (series of 15 fields) | 2012/01/16 08:00 |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |
| PRODUCTID | Ref. |  | I/E | Product | Product identifier | PRD01 |
| SUPPLYID | Ref. |  | I/E | Supply | Equipment identifier | SUP01 |
| KIND | String |  | I/E |  | Kind |  |

## Tours plan (ToursPlan)

Set of tour templates.

**Identifier:** TOURSPLANID · **Required:** TOURSPLANID, TOURSPLANNAME, TOURPLANID, TOURPLANNAME

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| TOURSPLANID | ID | Yes | I/E |  | Identifier of the tour template set | TSP01 |
| TOURSPLANNAME | String | Yes | I/E |  | Identifier of the tour template set | MaSemaineHabituelle |
| DESCRIPTION | String |  | I/E |  | Description |  |
| AREAID | Ref. |  | I/E | Region | Region this tour template set belongs to (refers to area.areaid) | REG\_001 |
| WORKSITEID | Ref. |  | I/E | Work site | Work site this tour template set belongs to | WS\_001 |
| HUMANRESOURCEID | Ref. |  | I/E | Human resource | Identifier of the resource that planned | HR\_001 |
| TOURPLANID | ID | Yes | I/E |  | Identifier of the tour template | TSP01 |
| TOURPLANNAME | String | Yes | I/E |  | Name of the tour template | MonLundiHabituel |
| TOURPLANDESCRIPTION | String |  | I/E |  | Description of the tour template |  |
| DAYOFWEEK | Integer |  | I/E |  | DAY code | 1-Lundi 2-Mardi etc. (from 1 to 7) |
| POSITION | Integer |  | I/E |  | Position of the tour template in the set | 1 |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |

<!-- REVIEW: In ToursPlan, TOURSPLANNAME has the description "Identifier of the tour template set" in the source (probably meant "Name"); kept as is. -->

## Tour plan customer (TourPlanCustomer)

Customer of a tour template.

**Identifier:** TOURPLANCUSTOMERID · **Required:** TOURSPLANID, CUSTOMERID, TOURPLANID

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| TOURPLANCUSTOMERID | ID |  | I/E |  | Identifier of the customer of the tour template | TPC01 |
| TOURSPLANID | Ref. | Yes | I/E | ToursPlan | Identifier of the tour template set | MaSemaineHabituelle |
| CUSTOMERID | Ref. | Yes | I/E | Customer | Customer identifier | CUST1 |
| TOURPLANID | Ref. | Yes | I/E |  | Identifier of the tour template | MonLundiHabituel |
| VISITDURATION | Duration |  | I/E |  | Visit duration |  |
| ARRIVALTIME | Time |  | I/E |  | Arrival time |  |
| CUSTOMERPOSITION | Integer |  | I/E |  | Customer position |  |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |

## Customer visit (VisitCustomer)

Appointment without an ID, identified only by its customer ID and a date matching the specific context (expected date, completion date).

**Identifier:** VISITCUSTOMERID · **Required:** VISITCUSTOMERID

| Field | Type | Req. | I/E | Reference | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| VISITCUSTOMERID | ID | Yes | I/E |  | Identifier of a customer, used to find a visit. Replaces an unknown appointment ID. To be used with any other appointment field | CUS\_001 |

Previous: [Calendars, unavailabilities, and on-call duties](exchange-model-calendars-unavailabilities-and-on-call.md)
Next: [Appointments](exchange-model-appointments.md)

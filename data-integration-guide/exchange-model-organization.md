---
description: "Exchange model reference: entities and fields of the Organization domain."
---

# Organization

## Region (Area)

Definition of a region: a geographic entity or an activity/trade used to create a pool to optimize.

**Identifier:** AREAID · **Required:** AREAID, AREANAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| AREAID (synonym: AREA\_ID) | ID | Yes | I/E |  | Region identifier (geographic entity or activity/trade) | REG\_001 or ACTIV\_AUTO or ZONE\_SO or 1 |
| AREANAME (synonym: AREA\_NAME) | String | Yes | I/E |  | Name of the region as it appears to the user | SUD-OUEST or AUTOMOBILE |
| DESCRIPTION (synonym: AREA\_DESCRIPTION) | String |  | I/E |  | Comment describing this region | Zone Sud-Ouest or Activité automobile |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1 · default: 1 |
| DOMAIN | String |  | I/E |  | Name of the domain the region is associated with |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| DEPRECATEDID | Ref. |  | I | Area | Used to replace one region reference with another (when a key changes in the external reference data) | R\_001 |
| CONTACTTITLE | String |  | I/E |  | Contact title | M. / MM. |
| CONTACTFIRSTNAME | String |  | I/E |  | Contact first name |  |
| CONTACTLASTNAME | String |  | I/E |  | Contact last name |  |
| CONTACTPOST | String |  | I/E |  | Job title |  |
| CONTACTCELLPHONE | String |  | I/E |  | Personal mobile phone |  |
| CONTACTWORKPHONE | String |  | I/E |  | Work mobile phone |  |
| CONTACTWORKEMAIL | String |  | I/E |  | Work email |  |
| CONTACTDESCRIPTION | String |  | I/E |  | Description |  |
| REFERENCEHRID | Ref. |  | I/E | HumanResource | External reference ID of the resource | HR001 |
| ADDRESS | Address |  | I/E |  | Postal address of the agency (street + street number) | 66 avenue du Maine |
| CITY | Address |  | I/E |  | City of the agency address | PARIS |
| CODEZONE | Address |  | I/E |  | Postcode of the agency address | 75014 |
| ADDRESSINFO | Address |  | I/E |  | Additional address information for the agency | 3ème étage, porte droite |
| COUNTRY | Address |  | I/E |  | ISO country code | FR, UK, DE, SP, CH etc. |
| X | X coord. |  | I/E |  | X coordinate of the requester (from geocoding, projected on a map) | 258470.17 |
| Y | Y coord. |  | I/E |  | Y coordinate of the requester (from geocoding, projected on a map) | 6247669.8 |
| XGEO | Longitude |  | I/E |  | Geographic longitude of the requester (GPS position) | 2.32168 |
| YGEO | Latitude |  | I/E |  | Geographic latitude of the requester (GPS position) | 48.83928 |
| XYNMEA | NMEA coord. |  | E |  | Geographic long/lat position of the agency (NMEA sentence used by some GPS devices) |  |
| GEOCODING\_TYPE | Geocoding |  | E |  | Geocoding type of the address (1: city, 2: street, 3: approximate street number, 4: exact street number, 5: geo-positioned) | 4 |
| GEOCODING\_SCORE | Geocoding |  | E |  | Geocoding score of the address, between 0.0 and 1.0 | 0,855 |
| BUILDING | Address |  | I/E |  | Building name | Bat. A |
| INITIALINPUT | Address |  | E |  | Initial address (address + postcode + city) | 66 avenue du Maine 75014 PARIS |
| DISTRICT | Address |  | I/E |  | Department |  |

## Work site type (WorkSiteType)

Definition of the work site type entity.

**Identifier:** WORKSITETYPEID · **Required:** WORKSITETYPEID, WORKSITETYPENAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| WORKSITETYPEID | ID | Yes | I/E |  | Work site type identifier | WST001 |
| WORKSITETYPENAME | String | Yes | I/E |  | Name of the work site type |  |
| AREAID | Ref. |  | I/E | Area | Region this work site type belongs to | REG\_001 |
| DESCRIPTION | String |  | I/E |  | Description |  |
| USAGE | String |  | I/E |  | Use of the work site | A:AGENCY,D:STANDARD |
| FILLER1 … FILLER5 | Text |  | I/E |  | Free text data field (alphanumeric) (series of 5 fields) |  |
| QUANTITY1 … QUANTITY5 | Real |  | I/E |  | Free numeric data field (real) (series of 5 fields) | -100.50 |
| LOGICAL1 … LOGICAL5 | Boolean |  | I/E |  | Free yes/no data field (Boolean) 1/0 or O/N or true/false (series of 5 fields) | 1 |
| DATE1 … DATE5 | Date |  | I/E |  | Free Date data field (series of 5 fields) | 16/01/2012 |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer type (0,"N",false) | 1 · default: 1 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |

## Work site (Worksite)

Definition of an agency (work site): the geographic entity to which resources, customer sites, and appointments are attached.

**Identifier:** WORKSITEID · **Required:** WORKSITEID, WORKSITENAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| WORKSITEID | ID | Yes | I/E |  | Agency identifier | WKS\_001 |
| WORKSITENAME (synonym: WORKSITE\_NAME) | String | Yes | I/E |  | Name of the agency as it appears to the user | Agence de PARIS |
| USAGE (synonym: WORKSITE\_TYPE, WORKSITETYPE) | String |  | I/E |  | Agency typology. Code used to distinguish the agency | A(Agency) or D(Standard) or S(Sector) |
| ADDRESS | Address |  | I/E |  | Postal address of the agency (street + street number) | 66 avenue du Maine |
| CITY | Address |  | I/E |  | City of the agency address | PARIS |
| CODEZONE | Address |  | I/E |  | Postcode of the agency address | 75014 |
| ADDRESSINFO | Address |  | I/E |  | Additional address information for the agency | 3ème étage, porte droite |
| COUNTRY | Address |  | I/E |  | ISO country code | FR, UK, DE, SP, CH etc |
| X | X coord. |  | I/E |  | X coordinate of the requester (from geocoding, projected on a map) | 258470.17 |
| Y | Y coord. |  | I/E |  | Y coordinate of the requester (from geocoding, projected on a map) | 6247669.8 |
| XGEO | Longitude |  | I/E |  | Geographic longitude of the requester (GPS position) | 2.32168 |
| YGEO | Latitude |  | I/E |  | Geographic latitude of the requester (GPS position) | 48.83928 |
| DESCRIPTION | String |  | I/E |  | Comment describing this agency | Agence principale de PARIS |
| AREAID (synonym: WORKSITE\_AREAID) | Ref. |  | I/E | Area | Region the agency belongs to | REG\_001 · default: the default region (id=1) is used if none is given … |
| XYNMEA | NMEA coord. |  | E |  | Geographic long/lat position of the agency (NMEA sentence used by some GPS devices) |  |
| GEOCODING\_TYPE | Geocoding |  | E |  | Geocoding type of the address (1: city, 2: street, 3: approximate street number, 4: exact street number, 5: geo-positioned) | 4 |
| GEOCODING\_SCORE | Geocoding |  | E |  | Geocoding score of the address, between 0.0 and 1.0 | 0.855 |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1 · default: 1 |
| BUILDING | Address |  | I/E |  | Building name | Bat. A |
| INITIALINPUT | Address |  | E |  | Initial address (address + postcode + city) | 66 avenue du Maine 75014 PARIS |
| DISTRICT | Address |  | I/E |  | Department |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| RESOURCETYPEID (synonym: JOBID) | Ref. |  | I/E | ResourceType | Resource/job type the work site is dedicated to | HRTYPE\_001 |
| CELLPHONE | String |  | I/E |  | Contact phone number (mobile) | 0606060606 |
| WORKFAX | String |  | I/E |  | Fax number (office) |  |
| WORKEMAIL | String |  | I/E |  | Contact email (work) | pierre.martin@societe.com |
| WORKPHONE | String |  | I/E |  | Contact phone number (work) | 0101010101 |
| STOCK | Real |  | I/E |  | stock | 10 |
| STOCK2 | Real |  | I/E |  | stock2 | 10 |
| DEPRECATEDID | Ref. |  | I | Worksite | Used to replace one agency reference with another (when a key changes in the external reference data) | WS\_001 |
| PARENTWORKSITEID | Ref. |  | I/E | Worksite | Parent agency | PWS\_001 |
| CONTACTTITLE | String |  | I/E |  | Contact title | M. / MM. |
| CONTACTFIRSTNAME | String |  | I/E |  | Contact first name |  |
| CONTACTLASTNAME | String |  | I/E |  | Contact last name |  |
| CONTACTPOST | String |  | I/E |  | Job title |  |
| CONTACTCELLPHONE | String |  | I/E |  | Personal mobile phone |  |
| CONTACTWORKPHONE | String |  | I/E |  | Work mobile phone |  |
| CONTACTWORKEMAIL | String |  | I/E |  | Work email |  |
| CONTACTDESCRIPTION | String |  | I/E |  | Description |  |
| REFERENCEHRID | Ref. |  | I/E | HumanResource | External reference ID of the resource | HR001 |
| FILLER1 … FILLER10 | Text |  | I/E |  | Free text data field (alphanumeric) (series of 10 fields) |  |
| QUANTITY1 … QUANTITY10 | Real |  | I/E |  | Free numeric data field (real) (series of 10 fields) | -100.50 |
| LOGICAL1 … LOGICAL10 | Boolean |  | I/E |  | Free yes/no data field (Boolean) 1/0 or O/N or true/false (series of 10 fields) | 1 |
| DATE1 … DATE10 | Date |  | I/E |  | Free Date data field (series of 10 fields) | 16/01/2012 |
| DATETIME1 … DATETIME10 | Datetime |  | I/E |  | Free Date/Time data field (same date as DATE1) (series of 10 fields) | 2012/01/16 08:00 |
| WORKSITETYPEID | Ref. |  | I/E | WorkSiteType | Agency typology. Code used to distinguish the agency | A or AGENCY or D or STANDARD or S or SECTOR or E or ALTERNATE |

<!-- REVIEW: in the Worksite table, the AREAID default text is truncated in the source ("… ") and the X/Y/XGEO/YGEO descriptions mention the "requester" although they describe the agency; kept as in the source. -->

## Sector type (SectorType)

Definition of the sector type entity.

**Identifier:** SECTORTYPEID · **Required:** SECTORTYPEID, SECTORTYPENAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| SECTORTYPEID | ID | Yes | I/E |  | Sector type identifier | ST001 |
| SECTORTYPENAME | String | Yes | I/E |  | Name of the sector type |  |
| AREAID | Ref. |  | I/E | Area | Region this sector type belongs to | REG\_001 |
| DESCRIPTION | String |  | I/E |  | Description |  |
| FILLER1 … FILLER5 | Text |  | I/E |  | Free text data field (alphanumeric) (series of 5 fields) |  |
| QUANTITY1 … QUANTITY5 | Real |  | I/E |  | Free numeric data field (real) (series of 5 fields) | -100.50 |
| LOGICAL1 … LOGICAL5 | Boolean |  | I/E |  | Free yes/no data field (Boolean) 1/0 or O/N or true/false (series of 5 fields) | 1 |
| DATE1 … DATE5 | Date |  | I/E |  | Free Date data field (series of 5 fields) | 16/01/2012 |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer type (0,"N",false) | 1 · default: 1 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |

## Sector (Sector)

Definition of profileSector.

**Identifier:** SECTORID · **Required:** SECTORID, SECTORNAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| SECTORID | ID | Yes | I/E |  | Sector identifier | SEC\_001 |
| SECTORNAME | String | Yes | I/E |  | Sector name |  |
| SECTORTYPEID (synonym: SECTOR\_TYPEID) | Ref. |  | I/E |  | Sector type |  |
| DESCRIPTION | String |  | I/E |  | Comment describing this sector |  |
| ACTIVE | Boolean |  | I/E |  | Activation (1, "O", true) / deactivation of the sector (0, "N", false) | 1 · default: 1 |
| CITIES (synonym: CITYIDS) | Ref. |  | I/E | City | List of the cities in this sector; | CITY\_001,CITY\_002 |
| AREAS (synonym: AREAIDS) | Ref. |  | I/E | Area | List of the regions in this sector | REG\_001,REG\_002 |
| ADDRESS | Address |  | I/E |  | Address of the sector/site (street + street number) | 66 avenue du Maine |
| CITY | Address |  | I/E |  | City of the sector/site address | PARIS |
| CODEZONE | Address |  | I/E |  | Postcode of the sector/site address | 75014 |
| ADDRESSINFO | Address |  | I/E |  | Additional address of the sector/site | 3ème étage, porte droite |
| COUNTRY | Address |  | I/E |  | ISO country code | FR, UK, DE, SP, CH etc. |
| X | X coord. |  | I/E |  | X coordinate of the sector/site (from a geocoding operation, projected on a map) | 258470.17 |
| Y | Y coord. |  | I/E |  | Y coordinate of the sector/site (from a geocoding operation, projected on a map) | 6247669.8 |
| XGEO | Longitude |  | I/E |  | Longitude of the sector/site (GPS position) | 2.32168 |
| YGEO | Latitude |  | I/E |  | Latitude of the sector/site (GPS position) | 48.83928 |
| XYNMEA | NMEA coord. |  | E |  | Geographic long/lat position of the requester (NMEA sentence used by some GPS devices) |  |
| GEOCODING\_TYPE | Geocoding |  | E |  | Geocoding type of the address (1: city, 2: street, 3: approximate street number, 4: exact street number, 5: geo-positioned) | 4 |
| GEOCODING\_SCORE | Geocoding |  | E |  | Geocoding score of the address, between 0.0 and 1.0 | 0,855 |
| BUILDING | Address |  | I/E |  | Building name | Bat. A |
| INITIALINPUT | Address |  | E |  | Initial address (address + postcode + city) | 66 avenue du Maine 75014 PARIS |
| DISTRICT | Address |  | I/E |  | Department |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| GEOMETRY\_WKT | String |  | I/E |  | WKT string of the assigned geometry | POLYGON ((591382.5625 2433836.8645833, 603487.24999999 2435622.8020835, 59138… |
| WORKSITEID | Ref. |  | I/E | Worksite | Agency this sector belongs to | WKS\_001 |
| CONTACTTITLE | String |  | I/E |  | Contact title | M. / MM. |
| CONTACTFIRSTNAME | String |  | I/E |  | Contact first name |  |
| CONTACTLASTNAME | String |  | I/E |  | Contact last name |  |
| CONTACTPOST | String |  | I/E |  | Job title |  |
| CONTACTCELLPHONE | String |  | I/E |  | Personal mobile phone |  |
| CONTACTWORKPHONE | String |  | I/E |  | Work mobile phone |  |
| CONTACTWORKEMAIL | String |  | I/E |  | Work email |  |
| CONTACTDESCRIPTION | String |  | I/E |  | Description |  |
| REFERENCEHRID | Ref. |  | I/E | HumanResource | External reference ID of the resource | HR001 |
| FILLER1 … FILLER10 | Text |  | I/E |  | Free text data field (alphanumeric) (series of 10 fields) |  |
| QUANTITY1 … QUANTITY10 | Real |  | I/E |  | Free numeric data field (real) (series of 10 fields) | -100.50 |
| LOGICAL1 … LOGICAL10 | Boolean |  | I/E |  | Free yes/no data field (Boolean) 1/0 or O/N or true/false (series of 10 fields) | 1 |
| DATE1 … DATE10 | Date |  | I/E |  | Free Date data field (series of 10 fields) | 16/01/2012 |
| DATETIME1 … DATETIME10 | Datetime |  | I/E |  | Free Date/Time data field (same date as DATE1) (series of 10 fields) | 2012/01/16 08:00 |
| SECTORWORKSITETYPEID | Ref. |  | I/E | SectorType | Work site type of the sector |  |

<!-- REVIEW: in the Sector table, the GEOMETRY_WKT example is truncated in the source; SECTORTYPEID has no entity in the Ref. column; XYNMEA mentions the "requester". Kept as in the source. -->

## City (City)

Definition of the city.

**Identifier:** CITYID · **Required:** CITYID

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| CITYID | ID | Yes | I/E |  | City identifier | CITY\_001 |
| CITYNAME | String |  | I/E |  | City name |  |
| CITYCODE | String |  | I/E |  | Postcode |  |
| DEPARTMENTCODE | String |  | I/E |  | District code |  |
| SECTORS (synonym: SECTORIDS) | Ref. |  | I/E | Sector | List of the sectors in this city | SEC\_001,SEC\_002 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| GOVERNMENTCODE | String |  | I/E |  | Government code |  |
| X | X coord. |  | E |  | X coordinate of the sector/site (from a geocoding operation, projected on a map) | 258470.17 |
| Y | Y coord. |  | E |  | Y coordinate of the sector/site (from a geocoding operation, projected on a map) | 6247669.8 |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |
| COUNTRY | String |  | I/E |  | Country code used for geocoding | default: <default country code defined in the map configuration for the e… |

<!-- REVIEW: in the City table, the COUNTRY default text is truncated in the source; kept as is. -->

## Team (Team)

Definition of a team (hierarchical grouping of resources).

**Identifier:** TEAMID · **Required:** TEAMID, TEAMNAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| TEAMID (synonym: TEAM\_ID) | ID | Yes | I/E |  | Team identifier | EQU\_002 |
| TEAMNAME (synonym: TEAM\_NAME) | String | Yes | I/E |  | Name of the team as it appears to the user |  |
| DESCRIPTION (synonym: TEAM\_DESCRIPTION) | String |  | I/E |  | Comment describing this team |  |
| AREAID (synonym: AREA\_ID) | Ref. |  | I/E | Area | Region the team belongs to | REG\_001 |
| LEADERID (synonym: LEADER\_ID) | Ref. |  | I/E | HumanResource | Team leader identifier | TECH\_001 |
| PARENTID (synonym: PARENT\_ID) | Ref. |  | I/E | Team | Parent team identifier | EQU\_001 |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1 · default: 1 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| DEPRECATEDID | Ref. |  | I | Team | Used to replace one team reference with another (when a key changes in the external reference data) | T\_001 |

## On-call sector type (DutySectorType)

Definition of the on-call sector type entity.

**Identifier:** DUTYSECTORTYPEID · **Required:** DUTYSECTORTYPEID, DUTYSECTORTYPENAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| DUTYSECTORTYPEID | ID | Yes | I/E |  | On-call sector type identifier | DST001 |
| DUTYSECTORTYPENAME | String | Yes | I/E |  | Name of the on-call sector type |  |
| AREAID | Ref. |  | I/E | Area | Region this on-call sector belongs to | REG\_001 |
| DESCRIPTION | String |  | I/E |  | Description |  |
| FILLER1 … FILLER5 | Text |  | I/E |  | Free text data field (alphanumeric) (series of 5 fields) |  |
| QUANTITY1 … QUANTITY5 | Real |  | I/E |  | Free numeric data field (real) (series of 5 fields) | -100.50 |
| LOGICAL1 … LOGICAL5 | Boolean |  | I/E |  | Free yes/no data field (Boolean) 1/0 or O/N or true/false (series of 5 fields) | 1 |
| DATE1 … DATE5 | Date |  | I/E |  | Free Date data field (series of 5 fields) | 16/01/2012 |
| ACTIVE | String |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer type (0,"N",false) | 1 · default: 1 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |

## On-call sector (DutySector)

Definition of an emergency work site: the geographic entity holding resources, customer sites, and appointments.

**Identifier:** DUTYSECTORID · **Required:** DUTYSECTORID, DUTYSECTORNAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| DUTYSECTORID | ID | Yes | I/E |  | Emergency identifier | WKS\_001 |
| DUTYSECTORNAME | String | Yes | I/E |  | Name of the emergency work site as it appears to the user | Site de travail de PARIS |
| ADDRESS | Address |  | I/E |  | Email address of the work site (street + street number) | 66 avenue du Maine |
| CITY | Address |  | I/E |  | City of the work site address | PARIS |
| CODEZONE | Address |  | I/E |  | Postcode of the work site address | 75014 |
| ADDRESSINFO | Address |  | I/E |  | Additional information on the work site address | 3ème étage, porte droite |
| COUNTRY | Address |  | I/E |  | ISO country code | FR, UK, DE, SP, CH etc. |
| X | X coord. |  | I/E |  | X coordinate of the requester (from geocoding, projected on a map) | 258470.17 |
| Y | Y coord. |  | I/E |  | Y coordinate of the requester (from geocoding, projected on a map) | 6247669.8 |
| XGEO | Longitude |  | I/E |  | Geographic longitude of the requester (GPS position) | 2.32168 |
| YGEO | Latitude |  | I/E |  | Geographic latitude of the requester (GPS position) | 48.83928 |
| DESCRIPTION | String |  | I/E |  | Comment describing this work site | Site de travail principal PARIS |
| AREAID | Ref. |  | I/E | Area | Region the work site belongs to | REG\_001 · default: the default region (id=1) is used if none is given … |
| XYNMEA | NMEA coord. |  | E |  | Long/lat coordinates of the work site (NMEA sentence used by some GPS devices) |  |
| GEOCODING\_TYPE | Geocoding |  | E |  | Geocoding type of the address (1: city, 2: street, 3: approximate street number, 4: exact street number, 5: geo-positioned) | 4 |
| GEOCODING\_SCORE | Geocoding |  | E |  | Geocoding score of the address, between 0.0 and 1.0 | 0,855 |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1 · default: 1 |
| BUILDING | Address |  | I/E |  | Building name | Bat. A |
| INITIALINPUT | Address |  | E |  | Initial address (address + postcode + city) | 66 avenue du Maine 75014 PARIS |
| DISTRICT | Address |  | I/E |  | Department |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| RESOURCETYPEID | Ref. |  | I/E | ResourceType | Resource/job type this on-call sector is dedicated to | HRTYPE\_001 |
| CELLPHONE | String |  | I/E |  | Contact phone number (mobile) | 0606060606 |
| WORKFAX | String |  | I/E |  | Fax number (office) |  |
| WORKEMAIL | String |  | I/E |  | Contact email (work) | pierre.martin@societe.com |
| WORKPHONE | String |  | I/E |  | Contact phone number (work) | 0101010101 |
| STOCK | Real |  | I/E |  | stock | 10 |
| STOCK2 | Real |  | I/E |  | stock2 | 10 |
| DEPRECATEDID | Ref. |  | I | DutySector | Used to replace one work site reference with another (when a key changes in the external reference data) | WS\_001 |
| DUTYTYPEIDS | Ref. |  | I/E | Duty | Identifier of the on-call duty types | DT\_001 |
| DUTYWEEKTYPEIDS | Ref. |  | I/E | DutyWeekType | Identifier of the on-call week types | DWT\_001 |
| PARENTWORKSITEID | Ref. |  | I/E | Worksite | Agency of this on-call sector | WS\_001 |
| CONTACTTITLE | String |  | I/E |  | Contact title | M. / MM. |
| CONTACTFIRSTNAME | String |  | I/E |  | Contact first name |  |
| CONTACTLASTNAME | String |  | I/E |  | Contact last name |  |
| CONTACTPOST | String |  | I/E |  | Job title |  |
| CONTACTCELLPHONE | String |  | I/E |  | Personal mobile phone |  |
| CONTACTWORKPHONE | String |  | I/E |  | Work mobile phone |  |
| CONTACTWORKEMAIL | String |  | I/E |  | Work email |  |
| CONTACTDESCRIPTION | String |  | I/E |  | Description |  |
| REFERENCEHRID | Ref. |  | I/E | HumanResource | External reference ID of the resource | HR001 |
| NEXTCLOSINGSTARTDAY | Date |  | I/E |  | Date of the next closing period beginning day. If a closing period with same ending-beginning already exists, don't add new one | 2021/05/01 |
| NEXTCLOSINGENDDAY | Date |  | I/E |  | Date of the next closing period ending day. If a closing period with same ending-beginning already exists, don't add new one | 2021/10/01 |
| FILLER1 … FILLER10 | Text |  | I/E |  | Free text data field (alphanumeric) (series of 10 fields) |  |
| QUANTITY1 … QUANTITY10 | Real |  | I/E |  | Free numeric data field (real) (series of 10 fields) | -100.50 |
| LOGICAL1 … LOGICAL10 | Boolean |  | I/E |  | Free yes/no data field (Boolean) 1/0 or O/N or true/false (series of 10 fields) | 1 |
| DATE1 … DATE10 | Date |  | I/E |  | Free Date data field (series of 10 fields) | 16/01/2012 |
| DATETIME1 … DATETIME10 | Datetime |  | I/E |  | Free Date/Time data field (same date as DATE1) (series of 10 fields) | 2012/01/16 08:00 |
| DUTYSECTORTYPEID | Ref. |  | I/E | DutySectorType | On-call sector type identifier | DST\_001 |

<!-- REVIEW: in the DutySector table, the ADDRESS description says "Adresse e-mail" (email address) in the source although it describes a postal address, and the AREAID default text is truncated; kept as in the source. -->

## Work site on-call day type (WorksiteDutyDayType)

Definition of an on-call day type of the work site.

**Identifier:** — · **Required:** DUTYSECTORID, DUTYDAYTYPEID

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| DUTYSECTORID (synonym: WORKSITEID) | Ref. | Yes | I/E | Worksite | External reference ID of the on-call sector | DS001 |
| DUTYDAYTYPEID | Ref. | Yes | I/E | DutyType | External reference ID of the on-call day type | DTT001Technician |
| KIND | String |  | I/E |  | Kind (1: Manager, 2: Supervisor, 3: technician, 4: Manager's work site) |  |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) | DELETE |

## Work site on-call week type (WorksiteDutyWeekType)

Definition of an on-call week type of the work site.

**Identifier:** — · **Required:** DUTYSECTORID, DUTYWEEKTYPEID

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| DUTYSECTORID (synonym: WORKSITEID) | Ref. | Yes | I/E | Worksite | External reference ID of the on-call sector | DS001 |
| DUTYWEEKTYPEID | Ref. | Yes | I/E | DutyType | External reference ID of the on-call week type | DTWT001Technician |
| KIND | String |  | I/E |  | Kind (1: Manager, 2: Supervisor, 3: technician, 4: Manager's work site) |  |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) | DELETE |

## Work site closing (WorkSiteClosing)

Work site closing.

**Identifier:** WORKSITECLOSINGID · **Required:** WORKSITEID, WORKSITECLOSINGID, STARTDATE, ENDDATE

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| WORKSITEID | Ref. | Yes | I/E | Worksite | Work site identifier | W001 |
| WORKSITECLOSINGID | ID | Yes | I/E |  | Work site closing assignment identifier | WCS01 |
| STARTDATE | Date (start) | Yes | I/E |  | Start date of the work period of this worksite closing in this agency |  |
| ENDDATE | Date (end) | Yes | I/E |  | End date of the work period of this worksite closing for this agency |  |
| DESCRIPTION | String |  | I/E |  | Description of the work day type |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| PREFERENCE | Integer |  | I/E |  | Preference level of the worksite closing for this agency (0 to 100) | 100 |
| MERGEMODE | Integer |  | I/E |  | Merge mode of the work site closing |  |
| PERIODICITYTYPEID | Ref. |  | I/E | PeriodicityType | Identifier of a predefined periodicity type (e.g. every Monday, or one week in three) applied to the work site assignment period | (identifier of a periodicitytype entity, defined by the user) |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |

## Sector work site closing (SectorWorkSiteClosing)

Sector work site closing.

**Identifier:** SECTORCLOSINGID · **Required:** SECTORWORKSITEID, SECTORCLOSINGID, STARTDATE, ENDDATE

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| SECTORWORKSITEID | Ref. | Yes | I/E | Sector | Sector identifier |  |
| SECTORCLOSINGID | ID | Yes | I/E |  | Sector Worksite closing assignment identifier | SWS01 |
| STARTDATE | Date (start) | Yes | I/E |  | Start date of the work period of this sector worksite closing in this agency |  |
| ENDDATE | Date (end) | Yes | I/E |  | End date of the work period of this sector worksite closing for this agency |  |
| DESCRIPTION | String |  | I/E |  | Description of the work day type |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| PREFERENCE | Integer |  | I/E |  | Preference level of the sector worksite closing for this agency (0 to 100) | 100 |
| MERGEMODE | Integer |  | I/E |  | Merge mode of the work site closing |  |
| PERIODICITYTYPEID | Ref. |  | I/E | PeriodicityType | Identifier of a predefined periodicity type (e.g. every Monday, or one week in three) applied to the work site assignment period | (identifier of a periodicitytype entity, defined by the user) |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |

## On-call sector closing (DutySectorClosing)

On-call sector closing.

**Identifier:** DUTYSECTORCLOSINGID · **Required:** DUTYSECTORID, DUTYSECTORCLOSINGID, STARTDATE, ENDDATE

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| DUTYSECTORID | Ref. | Yes | I/E | Sector | On-call sector identifier | AW001 |
| DUTYSECTORCLOSINGID | ID | Yes | I/E |  | On-call sector closing assignment identifier | AWCS001 |
| STARTDATE | Date (start) | Yes | I/E |  | Start date of the work period of this duty sector closing in this agency |  |
| ENDDATE | Date (end) | Yes | I/E |  | End date of the work period of this duty sector closing for this agency |  |
| DESCRIPTION | String |  | I/E |  | Description of the work day type |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| PREFERENCE | Integer |  | I/E |  | Preference level of the duty sector closing for this agency (0 to 100) | 100 |
| MERGEMODE | Integer |  | I/E |  | Merge mode of the on-call sector closing |  |
| PERIODICITYTYPEID | Ref. |  | I/E | PeriodicityType | Identifier of a predefined type of periodicity (i.e. every Monday, or one week in three) that will be applied to the dutysector assignment period | (identifier of a periodicitytype entity, defined by the user) |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |

## Restricted area (RestrictedArea)

Definition of the Restricted Area entity.

**Identifier:** RESTRICTEDAREAID · **Required:** RESTRICTEDAREAID, RESTRICTEDAREANAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| RESTRICTEDAREAID | ID | Yes | I/E |  | Restricted area identifier (refers to RestrictedArea.productid) | RS01 |
| RESTRICTEDAREANAME | String | Yes | I/E |  | Name of the restricted area | PARIS JO 2024 |
| DESCRIPTION | String |  | I/E |  | Description |  |
| ACTIVE | Boolean |  | I/E |  | Active |  |
| ABBREVIATION | String |  | I/E |  | Restricted area abbreviation |  |
| STARTDATE | String |  | I/E |  | Start date |  |
| ENDDATE | String |  | I/E |  | End date |  |
| AREAID | Ref. |  | I/E | Area | Region identifier (refers to area.areaid) | REG01 |
| ADDRESS | Address |  | I/E |  | Email address of the work site (street + street number) | 66 avenue du Maine |
| CITY | Address |  | I/E |  | City of the work site address | PARIS |
| CODEZONE | Address |  | I/E |  | Postcode of the work site address | 75014 |
| ADDRESSINFO | Address |  | I/E |  | Additional information on the work site address | 3ème étage, porte droite |
| COUNTRY | Address |  | I/E |  | ISO country code | FR, UK, DE, SP, CH etc. |
| X | X coord. |  | I/E |  | X coordinate of the requester (from geocoding, projected on a map) | 258470.17 |
| Y | Y coord. |  | I/E |  | Y coordinate of the requester (from geocoding, projected on a map) | 6247669.8 |
| XGEO | Longitude |  | I/E |  | Geographic longitude of the requester (GPS position) | 2.32168 |
| YGEO | Latitude |  | I/E |  | Geographic latitude of the requester (GPS position) | 48.83928 |
| XYNMEA | NMEA coord. |  | E |  | Long/lat coordinates of the work site (NMEA sentence used by some GPS devices) |  |
| GEOCODING\_TYPE | Geocoding |  | E |  | Geocoding type of the address (1: city, 2: street, 3: approximate street number, 4: exact street number, 5: geo-positioned) | 4 |
| GEOCODING\_SCORE | Geocoding |  | E |  | Geocoding score of the address, between 0.0 and 1.0 | 0,855 |
| BUILDING | Address |  | I/E |  | Building name | Bat. A |
| INITIALINPUT | Address |  | E |  | Initial address (address + postcode + city) | 66 avenue du Maine 75014 PARIS |
| DISTRICT | Address |  | I/E |  | District |  |
| WORKSITEID | Ref. |  | I/E | Worksite | Work site identifier (refers to worksite.worksiteid) | WS01 |
| GEOMETRY\_WKT | String |  | I/E |  | WKT string of the assigned geometry | POLYGON ((591382.5625 2433836.8645833, 603487.24999999 2435622.8020835, 59138… |
| DAY1MORNINGCLOSINGBEGINTIME … DAY7MORNINGCLOSINGBEGINTIME | Time |  | I/E |  | Day 1 morning opening time for the restricted area (series of 7 fields) | 06:00 |
| DAY1MORNINGCLOSINGENDTIME … DAY7MORNINGCLOSINGENDTIME | Time |  | I/E |  | Day 1 morning closing time for the restricted area (series of 7 fields) | 10:00 |
| DAY1EVENINGCLOSINGBEGINTIME … DAY7EVENINGCLOSINGBEGINTIME | Time |  | I/E |  | Day 1 evening opening time for the restricted area (series of 7 fields) | 16:00 |
| DAY1EVENINGCLOSINGENDTIME … DAY7EVENINGCLOSINGENDTIME | Time |  | I/E |  | Day 1 evening closing time for the restricted area (series of 7 fields) | 22:00 |
| DAYMORNINGCLOSINGBEGINTIME | Time |  | I |  | Morning opening time for the restricted area | 06:00 |
| DAYMORNINGCLOSINGENDTIME | Time |  | I |  | Morning closing time for the restricted area | 10:00 |
| DAYEVENINGCLOSINGBEGINTIME | Time |  | I |  | Evening opening time for the restricted area | 16:00 |
| DAYEVENINGCLOSINGENDTIME | Time |  | I |  | Evening closing time for the restricted area | 22:00 |

<!-- REVIEW: in the RestrictedArea table, the ADDRESS description says "Adresse e-mail" (email address) in the source, the "closing" times are described as opening/closing times of the area, and the GEOMETRY_WKT example is truncated; kept as in the source. In the three closing tables, SECTORWORKSITEID and DUTYSECTORID reference "Sector" in the source. -->

Previous: [Exchange model reference](exchange-model-reference.md)
Next: [Activity and skills](exchange-model-activity-and-skills.md)

---
description: "Exchange model reference: entities and fields of the Activity and skills domain."
---

# Activity and skills

## Intervention group (TaskTypeGroup)

Definition of an intervention group that gathers several intervention types.

**Identifier:** TASKTYPEGROUPID · **Required:** TASKTYPEGROUPID, TASKTYPEGROUPNAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| TASKTYPEGROUPID (synonym: TASK\_TYPE\_GROUPID, TASK\_TYPE\_GROUP\_ID) | ID | Yes | I/E |  | Intervention type group identifier | TTG\_001 |
| TASKTYPEGROUPNAME (synonym: TASK\_TYPE\_GROUPNAME, TASK\_TYPE\_GROUP\_NAME) | String | Yes | I/E |  | Name of the intervention type group as it appears to the user | Maintenance |
| DESCRIPTION (synonym: TASK\_TYPE\_GROUP\_DESCRIPTION) | String |  | I/E |  | Comment describing this intervention type group | Maintenance de matériel à forte valeur ajoutée |
| AREAID (synonym: TASK\_TYPE\_GROUP\_AREAID) | Ref. |  | I/E | Area | Region the intervention type group belongs to. This group is visible in all regions if this field is empty. | REG\_001 |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1 ; default: 1 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| DEPRECATEDID | Ref. |  | I | TaskTypeGroup | Used to replace one agency reference with another (when a key changes in the external reference data) | TTG001 |

## Intervention type (TaskType)

Definition of an intervention type.

**Identifier:** TASKTYPEID · **Required:** TASKTYPEID, DURATION, TASKTYPEGROUPID, TASKTYPENAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| TASKTYPEID (synonym: TASK\_TYPEID, TASK\_TYPE\_ID) | ID | Yes | I/E |  | Intervention type identifier | TT\_001 |
| DURATION | Duration | Yes | I/E |  | Default duration for an appointment of this intervention type (in minutes) | 90 |
| TASKTYPEGROUPID (synonym: TASK\_TYPE\_GROUP\_ID, TASK\_TYPE\_GROUPID) | Ref. | Yes | I/E | TaskTypeGroup | Group the intervention type belongs to | TTG\_001 |
| QUALIFICATIONS | Ref. list |  | I/E |  | List of the skills required to carry out this intervention type | QUA\_001;QUA\_002 |
| TASKTYPENAME (synonym: TASK\_TYPENAME, TASK\_TYPE\_NAME) | String | Yes | I/E |  | Name of the intervention type as it appears to the user |  |
| DESCRIPTION (synonym: TASK\_TYPE\_DESCRIPTION) | String |  | I/E |  | Comment describing this intervention type |  |
| AREAID (synonym: TASK\_TYPE\_AREAID) | Ref. |  | I/E | Area | Region the intervention type belongs to. This intervention type is visible in all regions if this field is empty. | REG\_001 |
| DEFAULT\_MANPOWER | Integer |  | I/E |  | Default number of resources required to carry out this intervention type | 1 ; default: 1 |
| MIN\_MANPOWER | Integer |  | I/E |  | Minimum number of resources required to carry out this intervention type (min 1) | 1 ; default: 1 |
| MAX\_MANPOWER | Integer |  | I/E |  | Maximum number of resources required to carry out this intervention type (max 10) | 1 ; default: 1 |
| PREFERENCE\_MONDAY | Integer |  | I/E |  | Preference level for placing this intervention type on Mondays (value between 0 and 100) | 0 |
| PREFERENCE\_TUESDAY | Integer |  | I/E |  | Preference level for placing this intervention type on Tuesdays (value between 0 and 100) | 0 |
| PREFERENCE\_WEDNESDAY | Integer |  | I/E |  | Preference level for placing this intervention type on Wednesdays (value between 0 and 100) | 0 |
| PREFERENCE\_THURSDAY | Integer |  | I/E |  | Preference level for placing this intervention type on Thursdays (value between 0 and 100) | 0 |
| PREFERENCE\_FRIDAY | Integer |  | I/E |  | Preference level for placing this intervention type on Fridays (value between 0 and 100) | 0 |
| PREFERENCE\_SATURDAY | Integer |  | I/E |  | Preference level for placing this intervention type on Saturdays (value between 0 and 100) | 0 |
| PREFERENCE\_SUNDAY | Integer |  | I/E |  | Preference level for placing this intervention type on Sundays (value between 0 and 100) | 0 |
| LOADING | Real |  | I/E |  | Load to transport |  |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1 ; default: 1 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| DEPRECATEDID | Ref. |  | I | TaskType | Used to replace one task type reference with another (when a key changes in the external reference data) | TT001 |
| PRIORITY | Integer |  | I/E |  | Priority associated with the task type, between 0 and 100. | 50 |
| TASKTYPEDETAILS | Ref. list |  | E | TaskTypeDetail | List of task type details for this task type <br/>(note: task type detail export links are possible only when the task type detail extrefs are unique | DETAIL1;DETAIL3;DETAIL8 |
| TASKTYPEDETAILCSVSET | CSV set |  | I/E |  | CSV set of task type details (the CSVSET allows a CSV import of TaskTypeDetail; it must be delimited by a textDelimiter, each value containing a textDelimiter must be enclosed in a double textDelimiter, and each textDelimiter character present in a value must be escaped with 3 textDelimiters) | "TASKTYPEDETAILID;TASKTYPEID;FILLER1\r DETAIL\_001;TT\_001;Filler first detail\… |
| CONFIRMATIONDELAY | String |  | I/E |  | Confirmation delay |  |

<!-- REVIEW: the source has an unclosed parenthesis in the TASKTYPEDETAILS description, and the TASKTYPEDETAILCSVSET example is truncated ("…"); both are kept as in the French page. -->

## Intervention type detail (TaskTypeDetail)

Definition of the detail of a task type.

**Identifier:** TASKTYPEDETAILID · **Required:** TASKTYPEDETAILID, TASKTYPEID

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| TASKTYPEDETAILID | ID | Yes | I/E |  | Identifier of the intervention type detail (task type) | TT\_001 |
| TASKTYPEID | Ref. | Yes | I/E | TaskType | Identifier of the intervention type (task type) | TT\_001 |
| TASKTYPEGROUPID | Ref. |  | I/E | TaskTypeGroup | Identifier of the intervention type group (task types) | TTG\_001 |
| FILLER1 … FILLER15 | Text |  | I/E |  | Free text (alphanumeric) data field (series of 15 fields) |  |
| QUANTITY1 … QUANTITY15 | Real |  | I/E |  | Free numeric (real) data field (series of 15 fields) | -100.50 |
| LOGICAL1 … LOGICAL15 | Boolean |  | I/E |  | Free yes/no (Boolean) data field 1/0 or O/N or true/false (series of 15 fields) | 1 |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |
| FILTER | String |  | I/E |  | Expression used to filter the propagation of the intervention type details to appointments | Logical1=1 |

## Skill (Qualification)

Definition of a skill.

**Identifier:** QUALIFICATIONID · **Required:** QUALIFICATIONID, QUALIFICATIONNAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| QUALIFICATIONID (synonym: QUALIFICATION\_ID) | ID | Yes | I/E |  | Skill identifier | QUA\_001 |
| QUALIFICATIONNAME (synonym: QUALIFICATION\_NAME) | String | Yes | I/E |  | Name of the skill as it appears to the user |  |
| DESCRIPTION (synonym: QUALIFICATION\_DESCRIPTION) | String |  | I/E |  | Comment describing this skill |  |
| ALWAYSMANDATORY | Boolean |  | I/E |  | The skill is mandatory to be assigned to this appointment. The appointment cannot be forced onto a technician who does not have this skill (for hazardous jobs, for example) |  |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1 ; default: 1 |
| AREAID | Ref. |  | I/E | Area | Region this authorization belongs to | REG\_001 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| DEPRECATEDID | Ref. |  | I | Qualification | Used to replace one qualification reference with another (when a key changes in the external reference data) | SK\_001 |
| QUALIFICATIONTYPE | String |  | I/E |  | Qualification type | 0 or 1 0: Skill [at least one must have it],1: Capability [all must… |

<!-- REVIEW: in the Qualification table, the AREAID description says "this authorization" (copied from Authorization in the source), and the QUALIFICATIONTYPE example is truncated ("…"); both are kept as in the French page. -->

## Authorization (Authorization)

Definition of an authorization.

**Identifier:** AUTHORIZATIONID · **Required:** AUTHORIZATIONID, AUTHORIZATIONNAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| AUTHORIZATIONID | ID | Yes | I/E |  | Authorization identifier | AUTH\_001 |
| AUTHORIZATIONNAME | String | Yes | I/E |  | Name of the authorization as it appears to the user |  |
| DESCRIPTION | String |  | I/E |  | Comment describing this authorization |  |
| ALWAYSMANDATORY | Boolean |  | I/E |  | The authorization is mandatory to be assigned to this appointment. |  |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1 ; default: 1 |
| AREAID | Ref. |  | I/E | Area | Region this authorization belongs to | REG\_001 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| DEPRECATEDID | Ref. |  | I | Authorization | Used to replace one authorization reference with another (when a key changes in the external reference data) | SKA\_001 |

## Completion status (CompletionType)

Definition of the completion types given to the appointment.

**Identifier:** COMPLETIONTYPEID · **Required:** COMPLETIONTYPEID, COMPLETIONTYPENAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| COMPLETIONTYPEID (synonym: COMPLETION\_TYPE\_ID) | ID | Yes | I/E |  | Identifier of the appointment completion message |  |
| COMPLETIONTYPENAME (synonym: COMPLETION\_TYPE\_NAME) | String | Yes | I/E |  | Text of the appointment completion message as it appears to the user |  |
| DESCRIPTION (synonym: COMPLETION\_TYPE\_DESCRIPTION) | String |  | I/E |  | Comment describing this appointment completion message |  |
| AREAID (synonym: AREA\_ID) | Ref. |  | I/E | Area | Region this appointment completion message type belongs to | REG\_001 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1 ; default: 1 |
| DEPRECATEDID | Ref. |  | I | CompletionType | Used to replace one agency reference with another (when a key changes in the external reference data) | CT001 |

## Follow-up (ToDoNextType)

Definition of the follow-up types to apply to the appointment.

**Identifier:** TODONEXTTYPEID · **Required:** TODONEXTTYPEID, TODONEXTTYPENAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| TODONEXTTYPEID (synonym: TODONEXT\_TYPEID, TODONEXT\_TYPE\_ID) | ID | Yes | I/E |  | Identifier of the next-action message for the appointment |  |
| TODONEXTTYPENAME (synonym: TODONEXT\_TYPENAME, TODONEXT\_TYPE\_NAME) | String | Yes | I/E |  | Text of the next-action message for the appointment as it appears to the user |  |
| DESCRIPTION (synonym: TODONEXT\_TYPE\_DESCRIPTION) | String |  | I/E |  | Comment describing this next-action message for the appointment |  |
| AREAID (synonym: AREA\_ID) | Ref. |  | I/E | Area | Region this next-action message type for the appointment belongs to | REG\_001 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1 ; default: 1 |
| DEPRECATEDID | Ref. |  | I | ToDoNextType | Used to replace one follow-up reference with another (when a key changes in the external reference data) | TN\_001 |

## Objective (Objective)

Definition of an objective not to be exceeded (for example: no more than 3 appointments of this kind per day over this period).

**Identifier:** OBJECTIVE\_KIND · **Required:** OBJECTIVE\_KIND, OBJECTIVE\_HOLDER\_KIND, OBJECTIVE\_HOLDERID, OBJECTIVE\_VALUE

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| OBJECTIVE\_KIND | ID | Yes | I/E |  | Kind of objective | TURNOVER/TAKEN/REALIZED/D.TURNVR/D.REALZD/D.TAKEN/D.MEET |
| OBJECTIVE\_HOLDER\_KIND | String | Yes | I/E |  | Kind of entity that holds this objective | RESOURCE or WORKSITE |
| OBJECTIVE\_HOLDERID (synonym: OBJECTIVE\_HOLDER\_ID) | Ref. | Yes | I/E |  | Identifier of the entity that holds this objective | TECH\_001 or WKS\_001 |
| OBJECTIVE\_TASKTYPEGROUPID (synonym: OBJECTIVE\_TASKTYPEGROUP\_ID) | Ref. |  | I/E | TaskTypeGroup | Task type group identifier | TTG\_001 |
| OBJECTIVE\_TASKTYPEID (synonym: OBJECTIVE\_TASKTYPE\_ID) | Ref. |  | I/E | TaskType | Task type identifier | TT\_001 |
| OBJECTIVE\_VALUE | Real | Yes | I/E |  | Ceiling value that this objective must not exceed each day between the start date and the end date | 2.0 |
| STARTDATE (synonym: OBJECTIVE\_START\_DATE, OBJECTIVE\_STARTDATE) | Date (start) |  | I/E |  | Date this objective starts to apply | 01/01/2012 |
| ENDDATE (synonym: OBJECTIVE\_END\_DATE, OBJECTIVE\_ENDDATE) | Date (end) |  | I/E |  | Date this objective stops applying | 2013/01/01 |
| ACTION (synonym: OBJECTIVE\_ACTION) | String |  | I/E |  | Action verb to delete the record (DELETE) |  |
| DESCRIPTION | String |  | I/E |  | Description of the objective |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |

## Selling period (SellingPeriod)

Definition of a selling period (a non-rolling optimization period, usually one month).

**Identifier:** SELLING\_PERIOD\_ID · **Required:** SELLING\_PERIOD\_ID, STARTDATE, ENDDATE

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| SELLING\_PERIOD\_ID (synonym: SELLING\_PERIODID) | ID | Yes | I/E |  | Selling period identifier |  |
| STARTDATE (synonym: START\_DATE) | Date (start) | Yes | I/E |  | Date this selling period starts to apply | 01/01/2012 |
| ENDDATE (synonym: END\_DATE) | Date (end) | Yes | I/E |  | Date this selling period stops applying | 31/01/2012 |
| SELLING\_PERIOD\_NAME (synonym: SELLING\_PERIODNAME) | String |  | I/E |  | Name of the selling period as it appears to the user |  |
| DESCRIPTION | String |  | I/E |  | Comment describing this selling period |  |
| AREAID (synonym: AREA\_ID) | Ref. |  | I/E | Area | Region this selling period belongs to | REG\_001 |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |

## Periodicity type (PeriodicityType)

Definition of the periodicity.

**Identifier:** PERIODICITYTYPEID · **Required:** PERIODICITYTYPEID, PERIODICITYTYPENAME, LENGTH

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| PERIODICITYTYPEID | ID | Yes | I/E |  | External identifier of the periodicity types | PER\_01 |
| PERIODICITYTYPENAME | String | Yes | I/E |  | Name of the periodicity type |  |
| DESCRIPTION | String |  | I/E |  | Description of this periodicity |  |
| UNIT | Integer |  | I/E |  | Code of the unit applied to all time values (1: Day, 2: Week, 3: Month) | 1 ; default: 1 |
| LENGTH | Integer | Yes | I/E |  | 1 |  |
| OPENDAYS | Ref. list |  | I/E |  | DAYCODE | 1-lundi 2-mardi etc. 0.2 (from 1 to 7) |
| CLOSEDAYS | Ref. list |  | I/E |  | DAYCODE | 1-lundi 2-mardi etc. 0.2 (from 1 to 7) |
| GAPLENGTH | Integer |  | I/E |  | Gap between occurrences |  |
| GAPSTART | Integer |  | I/E |  | Start of occurrences |  |
| CRONSELECTOR | String |  | I/E |  | Cron selector |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| DEPRECATEDID | Ref. |  | I | PeriodicityType | Used to replace one periodicity type reference with another (when a key changes in the external reference data) | WS\_001 |

<!-- REVIEW: in the PeriodicityType table, the LENGTH description is just "1" and the OPENDAYS/CLOSEDAYS Reference and Description columns hold "DAYCODE" and an example text; these look misplaced in the French source and are kept as is. -->

Previous: [Organization](exchange-model-organization.md)
Next: [Resources](exchange-model-resources.md)

---
description: "Exchange model reference: entities and fields of the Security and configuration domain."
---

# Security and configuration

## Right collection (RightCollection)

Definition of the right collection.

**Identifier:** RIGHTCOLLECTIONNAME · **Required:** RIGHTCOLLECTIONNAME, RIGHTNAMES

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| RIGHTCOLLECTIONNAME | ID | Yes | I/E |  | Name of the right collection | Accès administrateur |
| RIGHTNAMES | String | Yes | I/E |  | Names of the rights | ADMIN\_GUEST,ADMIN\_UPDATE |
| DESCRIPTION | String |  | I/E |  | Comment describing this right collection |  |
| AREAID | Ref. |  | I/E | Area | Region this right collection belongs to | REG\_001 |
| RIGHTCOLLECTIONID | String |  | I/E |  | Identifier of the right collection (optional) |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| ACTION | String |  | I/E |  | Action verb that triggers some specific import behaviors (DELETE) to remove rights from the collection |  |

## Right collection content (RightCollectioncontent)

Definition of the right collection.

**Identifier:** — · **Required:** RIGHTCOLLECTIONNAME, RIGHTNAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| RIGHTCOLLECTIONNAME | String | Yes | I/E |  | Name of the right collection | Accès administrateur |
| RIGHTNAME | String | Yes | I/E |  | Name of the right | ADMIN\_GUEST |
| DESCRIPTION | String |  | I/E |  | Comment describing this right collection |  |
| AREAID | Ref. |  | I/E | Area | Region this right collection belongs to | REG\_001 |
| RIGHTCOLLECTIONID | String |  | I/E |  | Identifier of the right collection (optional) |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| ACTION | String |  | I/E |  | Action verb that triggers some specific import behaviors (DELETE) to remove a right from a collection |  |

## Group (Group)

Definition of the user profile.

**Identifier:** — · **Required:** GROUPNAME, COLLECTIONNAMES

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| GROUPNAME (synonym: USERGROUPNAME) | String | Yes | I/E |  | Name of the profile | Administrateur |
| COLLECTIONNAMES (synonym: RIGHTCOLLECTIONNAMES) | Ref. list | Yes | I/E | RightCollection | Names of the right collections | Accès administrateur, Accès Centre d'appels |
| DESCRIPTION | String |  | I/E |  | Comment describing this user profile |  |
| AREAID | Ref. |  | I/E | Area | Region this group belongs to | REG\_001 |
| USERGROUPID | String |  | I/E |  | Identifier of the group |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| ACTION | String |  | I/E |  | Action verb that triggers some specific import behaviors (DELETE) to remove a right collection from a profile |  |

## Application log subscription (ApplicationLogSubscription)

Subscribe to logging details for a user profile.

**Identifier:** — · **Required:** USERPROFILE, LOGTYPE, LOGLEVEL

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| USERPROFILE | String | Yes | I/E |  | User profile name (not used when the RIGHTCOLLECTIONNAME field is mandatory) | ADMIN |
| LOGTYPE | String | Yes | I/E |  | Log type (can be either a code or a name) | entity\_creation(100),entity\_update(150),entity\_disable(200),<br/>import\_warn(… |
| LOGLEVEL | String | Yes | I/E |  | Error level (can be either a code or a name) | DEBUG(10),INFO(20),ALERT(30),WARN(40),ERROR(50),SEVERE(60),FATAL(99); |
| RIGHTCOLLECTIONNAME | String |  | I/E |  | Name of the right collection (optional field used with the USERPROFILE field, which is mandatory by default) | Accès administrateur |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |

<!-- REVIEW: the LOGTYPE example is truncated ("import_warn(…") in the French source; kept as is. -->

## Custom configuration (CustomConfiguration)

Definition of the custom configuration properties.

**Identifier:** — · **Required:** CUSTOMCONFIGURATIONNAME, PROPERTYNAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| CUSTOMFAMILY | String |  | E |  | Property family |  |
| CUSTOMCATEGORY | String |  | E |  | Property category |  |
| CUSTOMCONFIGURATIONNAME | String | Yes | I/E |  | Name of the custom configuration |  |
| PROPERTYNAME | String | Yes | I/E |  | Name of the property |  |
| SUBSETNAME | String |  | I/E |  | Name of the subset |  |
| DESCRIPTION | String |  | I/E |  | Description |  |
| PROPERTYVALUE | String |  | I/E |  | Value of the property |  |
| DEFAULTVALUE | String |  | E |  | Default value |  |
| ISOVERRIDDEN | Boolean |  | I/E |  | Indicates whether the default value was overridden by configuration (XML or database) |  |
| AREAID | String |  | I/E |  | Region this configuration belongs to | REG\_001 |

## Appearance (Appearance)

Definition of the appearance.

**Identifier:** APPEARANCEID · **Required:** APPEARANCEID

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| APPEARANCEID | ID | Yes | I/E |  | Identifier of the appearance |  |
| APPEARANCENAME | String |  | I/E |  | Name of the appearance |  |
| DESCRIPTION | String |  | I/E |  | Description |  |
| CSSCLASS | String |  | I/E |  | CSS class | gssevt.app.ttgAUTRE |
| HTMLCOLOR | String |  | I/E |  | HTML color | #ffd640 |
| AREAID | Ref. |  | I/E | Area | Region this appearance belongs to | REG\_001 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| OPACITY | Integer |  | I/E |  | Degree of transparency of the appearance |  |
| THICKNESS | Integer |  | I/E |  | Thickness of the style |  |
| PHOTO | String |  | I/E |  | Path to the image |  |
| WORKSITEID | Ref. |  | I/E | Worksite | Work site this appearance belongs to | WS001 |
| APPEARANCESTYLE | Text |  | I/E |  | Definition of the appearance style | background-color: #d5a6bd !important; |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |

## Typology (Typology)

Typology.

**Identifier:** TYPOLOGYID · **Required:** TYPOLOGYID, TYPOLOGYNAME, ENTITY, FIELDNAME, GLOSSARYITEMID

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| TYPOLOGYID | ID | Yes | I/E |  | Identifier of the typology | TYP01 |
| TYPOLOGYNAME | String | Yes | I/E |  | Name of the typology |  |
| DESCRIPTION | String |  | I/E |  | Description |  |
| AREAID | Ref. |  | I/E | Area | Region this typology belongs to | REG\_001 |
| ENTITY | String | Yes | I/E |  | *Description not provided in the model.* |  |
| FIELDNAME | String | Yes | I/E |  | Name of the field\r put("GROUP\_NAME","FILLER\_1") | GROUP NAME |
| GLOSSARYITEMID | ID | Yes | I/E |  | Identifier of the glossary item | G01 |
| RANK | Integer |  | I/E |  | Rank |  |
| LABEL | String |  | I/E |  | Name of the label |  |
| CODE | String |  | I/E |  | Code |  |
| RESOURCEKEY | String |  | I/E |  | Resource key |  |
| PARENTTYPOLOGYID | Ref. |  | I/E | Typology | Identifier of the parent typology | P01 |
| PARENTGLOSSARYITEMID | ID |  | I/E |  | Identifier of the parent glossary item | PG01 |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |

## Common (Common)

General definition.

**Identifier:** — · **Required:** none

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| AUTHOR | String |  | I/E |  | Code used to sign the record so that you know which application made the last change | Nomadia Field Service |
| CURRENT\_DATE (synonym: OPERATION\_DATE) | String |  | I/E |  | Date/time the record was last modified |  |
| CONTEXT | String |  | I/E |  | Indicates the context in which the entity was saved: in the interface, in the background, through an import, or through a web service |  |
| OPERATORID | String |  | I/E |  | Identifier of the user performing the action |  |
| OPERATORKEY | String |  | I/E |  | Internal ID of the user performing the action |  |
| CIRCULATIONLISTENERID | String |  | I/E |  | When an export action results from an event listened to by Circulation, indicates the name of the listener involved |  |
| CIRCULATIOMESSAGEINFOID | String |  | I/E |  | When an export action results from an event listened to by Circulation, indicates the content of the Circulation information message |  |

Previous: [Vehicles, equipment, materials, and stock](exchange-model-vehicles-equipment-materials-and-stock.md)
Next: [Exports only](exchange-model-export-only-entities.md)

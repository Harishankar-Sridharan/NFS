---
description: "Exchange model reference: entities and fields of the Vehicles, equipment, materials, and stock domain."
---

# Vehicles, equipment, materials, and stock

## Vehicle (Vehicle)

Definition of vehicles.

**Identifier:** VEHICLEID · **Required:** VEHICLEID, VEHICLENAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| VEHICLEID | ID | Yes | I/E |  | Vehicle identifier |  |
| VEHICLENAME | String | Yes | I/E |  | Name of the vehicle as it appears to the user |  |
| FLEETNAME | String |  | I/E |  | Name of the fleet this vehicle belongs to |  |
| VEHICLETYPE | Integer |  | I/E |  | Vehicle type |  |
| DESCRIPTION | String |  | I/E |  | Comment describing this vehicle |  |
| AREAID | Ref. |  | I/E | Region | Region this vehicle belongs to | REG\_001 |
| WORKSITEID | Ref. |  | I/E | Work site | Agency this vehicle belongs to | WKS\_001 |
| QUANTITY1\_MAX … QUANTITY5\_MAX | Integer |  | I/E |  | Maximum weight carried by the vehicle (series of 5 fields) |  |
| QUANTITY1\_BEGIN … QUANTITY5\_BEGIN (synonym: QUANTITY1\_START) | Integer |  | I/E |  | Quota1 at departure supported by the vehicle (series of 5 fields) |  |
| QUANTITY1\_END … QUANTITY5\_END | Integer |  | I/E |  | Weight at arrival carried by the vehicle (series of 5 fields) |  |
| CO2 | Real |  | I/E |  | Amount of CO2 emitted by the vehicle per 100 km |  |
| SPEEDMAX | Real |  | I/E |  | Maximum speed of the vehicle |  |
| COST\_BY\_KM | Real |  | I/E |  | Cost per kilometer of the vehicle |  |
| COST\_BY\_DAY | Real |  | I/E |  | Daily cost of using the vehicle |  |
| CONTROL\_DATE | Date |  | I/E |  | Date of the vehicle's next technical inspection |  |
| MANUFACTURE\_DATE | Date |  | I/E |  | Vehicle manufacture date |  |
| LICENSE | String |  | I/E |  | Vehicle registration number |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| GROUPNAME | String |  | I/E |  | Group name |  |
| ROUTINGPROFILE | String |  | I/E |  | Routing profile (=Undefined;1=Car;3=Truck;5=Light delivery vehicle;7=Delivery truck;8=Bus;9=Emergency vehicle;10=Emergency truck;11=Taxi;13=Bike;14=Pedestrian) |  |
| LOADING1\_MAX | Integer |  | I/E |  | Maximum weight carried by the vehicle |  |
| LOADING2\_MAX | Integer |  | I/E |  | Maximum volume transported by the vehicle |  |
| LOADING1\_BEGIN | Integer |  | I/E |  | Initial weight carried by the vehicle |  |
| LOADING2\_BEGIN | Integer |  | I/E |  | Initial volume carried by the vehicle |  |
| LOADING1\_END | Integer |  | I/E |  | Weight at arrival carried by the vehicle |  |
| LOADING2\_END | Integer |  | I/E |  | Volume at arrival carried by the vehicle |  |
| MOTORIZATION | String |  | I/E |  | Motorization | ELECTRIC,THERMIC,HYBRID |
| CHARGINGPLUGCOMPATIBILITY | String |  | I/E |  | Charging plug compatibility | LEVEL0,LEVEL1,LEVEL2,LEVEL3,LEVEL4,LEVEL5 |
| POWERBYDISTANCE | Real |  | I/E |  | Power by distance |  |
| BATTERYCAPACITY | Real |  | I/E |  | Battery capacity(by Kwh) |  |
| DISTANCEAUTONOMY | Integer |  | I/E |  | Distance autonomy(by Km) |  |
| BATTERYDATEBEGIN | Date |  | I/E |  | Battery date begin |  |

## Tracking equipment (Equipment)

Definition of GPS tracking equipment (Tracking).

**Identifier:** EQUIPMENTID · **Required:** EQUIPMENTID, EQUIPMENTNAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| EQUIPMENTID | ID | Yes | I/E |  | Geolocation equipment identifier |  |
| EQUIPMENTNAME | String | Yes | I/E |  | Name of the geolocation equipment as it appears to the user |  |
| EQUIPMENTTYPE | String |  | I/E |  | Geolocation equipment type |  |
| DESCRIPTION | String |  | I/E |  | Comment describing this geolocation equipment |  |
| AREAID | Ref. |  | I/E | Region | Region this geolocation equipment belongs to | REG\_001 |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1 · default 1 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |

## Tracking equipment position (EquipmentPosition)

Position of the equipment monitored by GPS (tracking).

**Identifier:** — · **Required:** EQUIPMENTID, POSITION\_DATETIME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| EQUIPMENTID | Ref. | Yes | I/E | Equipment | Geolocation equipment identifier |  |
| POSITION\_DATETIME | Date-time | Yes | I/E |  | Date and time of the equipment's last position |  |
| RESOURCEID | Ref. |  | E | Human resource | Identifier of the field worker assigned to the equipment |  |
| VEHICLEID | Ref. |  | E | Vehicle | Identifier of the vehicle assigned to the equipment |  |
| XGEO | Longitude |  | I/E |  | Comment describing this geolocation equipment |  |
| YGEO | Latitude |  | I/E |  | Region this geolocation equipment belongs to |  |
| SPEED | Integer |  | I/E |  | Speed of the mobile equipment |  |
| BEARING | Integer |  | I/E |  | Bearing of the mobile equipment |  |
| STATUS | Integer |  | I/E |  | Status of the mobile equipment |  |
| FLAGS | Integer |  | I/E |  | Binary flags describing the state of the equipment |  |
| POSITION\_METHOD | Integer |  | I/E |  | Positioning method |  |
| ACCURACY | Integer |  | I/E |  | Accuracy of the mobile equipment |  |
| GPS\_STATUS | Integer |  | I/E |  | GPS signal status of the mobile equipment (0: no signal, 1: online, 2: offline) |  |
| BATTERYLEVEL | Integer |  | I/E |  | Battery level of the mobile equipment (in %) |  |

<!-- REVIEW: the XGEO and YGEO descriptions in the source repeat the descriptions of DESCRIPTION and AREAID (probable copy-paste); kept as in the source. -->

## Hr-Vehicle-Equipment (HrVehicleEquipment)

Definition of the time-based assignments between the resource, the GPS equipment, and the vehicle.

**Identifier:** — · **Required:** RESOURCEID, VEHICLEID

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| RESOURCEID | Ref. | Yes | I/E | Human resource | Identifier of the resource on board the vehicle |  |
| EQUIPMENTID | Ref. |  | I/E | Equipment | Geolocation equipment identifier |  |
| VEHICLEID | Ref. | Yes | I/E | Vehicle | Vehicle identifier |  |
| STARTDATE (synonym: START\_DATE) | Date (start) |  | I/E |  | Start date of the association between the resource, the vehicle, and/or the geolocation equipment |  |
| ENDDATE (synonym: END\_DATE) | Date (end) |  | I/E |  | End date of the association between the resource, the vehicle, and/or the geolocation equipment |  |
| STARTTIME (synonym: START\_TIME) | Time |  | I/E |  | Start time of the association between the resource, the vehicle, and/or the geolocation equipment |  |
| ENDTIME (synonym: END\_TIME) | Time |  | I/E |  | End time of the association between the resource, the vehicle, and/or the geolocation equipment |  |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |

## Materials (Supply)

Definition of the materials entity.

**Identifier:** — · **Required:** SUPPLYID, SUPPLYNAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| SUPPLYID | String | Yes | I/E |  | Materials identifier | SC001 |
| SUPPLYNAME | String | Yes | I/E |  | Materials name |  |
| DESCRIPTION | String |  | I/E |  | Description |  |
| AREAID | Ref. |  | I/E | Region | Region these materials belong to | REG\_001 |
| STOCK | Real |  | I/E |  | Stock | 10 |
| LOADING | Real |  | I/E |  | Loading (e.g. weight) | 10 |
| STOCK2 | Real |  | I/E |  | Stock2 | 10 |
| LOADING2 | Real |  | I/E |  | Loading2 (e.g. volume) | 10 |
| DURATION | Duration |  | I/E |  | Duration | 30 |
| MANPOWER | Integer |  | I/E |  | Human resources requested |  |
| PRIORITY | Integer |  | I/E |  | Priority |  |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1 · default 1 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| FILLER1 … FILLER10 | Text |  | I/E |  | Free text (alphanumeric) data field (series of 10 fields) |  |
| QUANTITY1 … QUANTITY10 | Real |  | I/E |  | Free numeric (real) data field (series of 10 fields) | -100.50 |
| LOGICAL1 … LOGICAL10 | Boolean |  | I/E |  | Free yes/no (Boolean) data field 1/0 or O/N or true/false (series of 10 fields) | 1 |
| DATE1 … DATE10 | Date |  | I/E |  | Free Date data field (series of 10 fields) | 16/01/2012 |
| DATETIME1 … DATETIME10 | Date-time |  | I/E |  | Free Date/Time data field (same date as DATE1) (series of 10 fields) | 2012/01/16 08:00 |
| WORKSITEID | Ref. |  | I/E | Work site | Work site identifier | WS001 |

## Materials assignment (SupplyResource)

Assignment of materials to a field worker.

**Identifier:** — · **Required:** SUPPLYID, RESOURCEID

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| SUPPLYASSIGNMENTID | String |  | I/E |  | Materials assignment identifier |  |
| SUPPLYID | Ref. | Yes | I/E | Supply | Field worker / materials assignment identifier | SUP01 |
| RESOURCEID | Ref. | Yes | I/E | Human resource | Field worker identifier | HR001 |
| STARTDATE | Date (start) |  | I/E |  | End date of this resource's work period for these materials |  |
| ENDDATE | Date (start) |  | I/E |  | End date of this resource's work period for these materials |  |
| ACTION | String |  | I/E |  | Action verb to delete the record (DELETE) |  |

<!-- REVIEW: in the source, the STARTDATE description says "end date" (like ENDDATE) and both have the type "Date (début)"; kept as in the source. -->

## Product (Product)

Definition of the product entity.

**Identifier:** — · **Required:** PRODUCTID, PRODUCTNAME, PRODUCTFAMILYID

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| PRODUCTID | String | Yes | I/E |  | Product identifier | PRD001 |
| PRODUCTNAME | String | Yes | I/E |  | Product name |  |
| PRODUCTFAMILYID | Ref. | Yes | I/E | Product family | Product family identifier | PRDFAM001 |
| AREAID | Ref. |  | I/E | Region | Region this product belongs to | REG\_001 |
| STOCK | Real |  | I/E |  | Stock | 10 |
| LOADING | Real |  | I/E |  | Loading (e.g. weight) | 10 |
| STOCK2 | Real |  | I/E |  | Stock2 | 10 |
| LOADING2 | Real |  | I/E |  | Loading2 (e.g. volume) | 10 |
| DURATION | Duration |  | I/E |  | Duration | 30 |
| MANPOWER | Integer |  | I/E |  | Human resources requested |  |
| PRIORITY | Integer |  | I/E |  | Priority |  |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1 · default 1 |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| FILLER1 … FILLER10 | Text |  | I/E |  | Free text (alphanumeric) data field (series of 10 fields) |  |
| QUANTITY1 … QUANTITY10 | Real |  | I/E |  | Free numeric (real) data field (series of 10 fields) | -100.50 |
| LOGICAL1 … LOGICAL10 | Boolean |  | I/E |  | Free yes/no (Boolean) data field 1/0 or O/N or true/false (series of 10 fields) | 1 |
| DATE1 … DATE10 | Date |  | I/E |  | Free Date data field (series of 10 fields) | 16/01/2012 |
| DATETIME1 … DATETIME10 | Date-time |  | I/E |  | Free Date/Time data field (same date as DATE1) (series of 10 fields) | 2012/01/16 08:00 |
| DESCRIPTION | String |  | I/E |  | Description |  |
| WORKSITEID | Ref. |  | I/E | Work site | Work site identifier |  |
| UNITPRICE | Real |  | I/E |  | Unit price |  |

## Product family (ProductFamily)

Definition of the product family entity.

**Identifier:** — · **Required:** PRODUCTFAMILYID, PRODUCTFAMILYNAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| PRODUCTFAMILYID | String | Yes | I/E |  | Product family identifier | PRDFAM001 |
| PRODUCTFAMILYNAME | String | Yes | I/E |  | Product family name |  |
| DESCRIPTION | String |  | I/E |  | Description |  |
| ABBREVIATION | String |  | I/E |  | Abbreviation |  |
| AREAID | Ref. |  | I/E | Region | Region this product family belongs to | REG\_001 |
| ACTIVE | Boolean |  | I/E |  | Activation (1,"O",true) / Deactivation of the site/customer (0,"N",false) | 1 · default 1 |

## Stock (Stock)

Definition of the Stock entity.

**Identifier:** — · **Required:** STOCKAMOUNT, PRODUCTID

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| STOCKAMOUNT | Integer | Yes | I/E |  | Stock quantity | 10 |
| THRESHOLD | Integer |  | I/E |  | Stock threshold | 2 |
| CAPACITY | Integer |  | I/E |  | Stock capacity | 25 |
| DESCRIPTION | String |  | I/E |  | Stock description |  |
| WAREHOUSELOCATION | String |  | I/E |  | Warehouse location |  |
| WAREHOUSELOCATIONDETAIL | String |  | I/E |  | Warehouse location detail |  |
| MAXOLDNESS | Integer |  | I/E |  | Maximum age |  |
| LASTINVENTORYDATE | Date |  | I/E |  | Date of the last inventory | 11/09/2023 |
| PRODUCTID | Ref. | Yes | I/E | Product | Product identifier (refers to product.productid) | PRD01 |
| WORKSITEID | Ref. |  | I/E | Work site | Work site identifier (refers to worksite.worksiteid) | WS01 |
| RESOURCEID | Ref. |  | I/E | Human resource | Resource identifier (refers to resource.resourceid) | HR01 |

## Stock movement (StockMovement)

Definition of the stock movement entity.

**Identifier:** — · **Required:** MOVEPRODUCTID, SOURCESTOCKID, TARGETSTOCKID, MOVEMENTKIND, AMOUNT

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| MOVEPRODUCTID | Ref. | Yes | I/E | Product | Product identifier (refers to product.productid) | PRD01 |
| SOURCESTOCKID | Ref. | Yes | I/E |  | Source stock identifier (refers to stock) | WS01 |
| TARGETSTOCKID | Ref. | Yes | I/E |  | Target stock identifier (refers to stock) | WS02 |
| MOVEMENTKIND | String | Yes | I/E |  | Inventory type | INVENTAIRE, LIQUIDATION, FROM\_SUPPLIER\_TO\_WS, FROM\_SUPPLIER\_TO\_HR, FROM\_WS\_TO… |
| AMOUNT | Integer | Yes | I/E |  | Amount |  |
| DATEMOVEMENT | Date |  | I/E |  | Movement date | 11/09/2023 |
| SUPPLIERID | Ref. |  | I/E | Supplier | Supplier identifier (refers to supplier.supplierid) | Supp01 |
| SUPPLIERNAME | String |  | I/E |  | Supplier name | ABC company |
| CONSUMERKIND | String |  | I/E |  | Consumer type | CUSTOMER,PROJECT,APPOINTMENT |

<!-- REVIEW: the MOVEMENTKIND example list is truncated in the source ("FROM_WS_TO…"); kept as is. -->

## Supplier (Supplier)

Definition of the Supplier entity.

**Identifier:** — · **Required:** SUPPLIERID, SUPPLIERNAME

| Field | Type | Req. | I/E | Ref. | Description | Example / default |
| --- | --- | --- | --- | --- | --- | --- |
| SUPPLIERID | String | Yes | I/E |  | Supplier identifier | SUP10 |
| SUPPLIERNAME | String | Yes | I/E |  | Supplier name | ABC Co., |
| ABBREVIATION | String |  | I/E |  | Supplier abbreviation |  |
| DESCRIPTION | String |  | I/E |  | Description |  |
| ACTIVE | Boolean |  | I/E |  | Active |  |
| AREAID | Ref. |  | I/E | Region | Region identifier (refers to area.areaid) | REG01 |
| WORKSITEID | Ref. |  | I/E | Work site | Work site identifier (refers to worksite.worksiteid) | WS01 |

Previous: [Appointments](exchange-model-appointments.md)

Next: [Security and configuration](exchange-model-security-and-configuration.md)

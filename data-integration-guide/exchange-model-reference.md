---
description: Complete reference of the entities and fields of the Nomadia Field Service exchange model.
---

# Exchange model reference

This appendix reproduces the complete exchange model and the field descriptions of the application. Series of numbered fields (for example FILLER1 … FILLER5) are grouped on one line.

| Column | Meaning |
| --- | --- |
| Field | Technical name to use in files and web services; accepted synonyms in parentheses. |
| Type | Data type (see the type dictionary); "Ref.": identifier of another entity. |
| Req. | "Yes" if the field is required. |
| I/E | I: import only; E: export only; I/E: both. |
| Ref. | Referenced entity. |
| Example / default | Example and default value from the model (when they exist). |

The descriptions come from the exchange model of the application. Some historical wording has been kept as is; only the product terminology has been updated.

## Domains

| Domain | Entities |
| --- | --- |
| [Organization](exchange-model-organization.md) | Area, WorkSiteType, Worksite, SectorType, Sector, City, Team, DutySectorType, DutySector, WorksiteDutyDayType, WorksiteDutyWeekType, WorkSiteClosing, SectorWorkSiteClosing, DutySectorClosing, RestrictedArea |
| [Activity and skills](exchange-model-activity-and-skills.md) | TaskTypeGroup, TaskType, TaskTypeDetail, Qualification, Authorization, CompletionType, ToDoNextType, Objective, SellingPeriod, PeriodicityType |
| [Resources](exchange-model-resources.md) | HumanResource, SubContractor, ResourceType, ResourceFunction, ResourcetypePriority, ResourcetypeGroupPriority, ResourceJobType, JobTypePriority, JobTypeGroupPriority, FunctionPriority, FunctionGroupPriority, ResourceQualification, TaskPriorities, ResourcePriority, ResourceWorksite, ResourceDutySector, ResourceJobProfile, Crew, UserPerimeter, UserPreference |
| [Calendars, unavailabilities, and on-call duties](exchange-model-calendars-unavailabilities-and-on-call.md) | WorkdayType, WorkWeekType, ResourceWorkday, ResourceWorkWeek, PublicHoliday, UnavailabilityType, Unavailability, ExpressUnavailability, ExceptLocationType, ExceptLocation, AgendaControlledDate, DutyType, DutyWeekType, Duty, DutyWeek, DutyReplacement, BusinessLocation, DepotBusinessLocation, BusinessClosingPeriod, DepotClosingPeriod |
| [Customers](exchange-model-customers.md) | Orderer, CustomerType, CustomerKind, Customer, Contact, CustomerWorkday, ClosingPeriod, Project, ProjectDetail, ToursPlan, TourPlanCustomer, VisitCustomer |
| [Appointments](exchange-model-appointments.md) | Appointment, AppointmentCustomer, AppointmentDetail, AchievementSlot, Parcel, GroupedPickupDelivery, AgendaMarker |
| [Vehicles, equipment, materials, and stock](exchange-model-vehicles-equipment-materials-and-stock.md) | Vehicle, Equipment, EquipmentPosition, HrVehicleEquipment, Supply, SupplyResource, Product, ProductFamily, Stock, StockMovement, Supplier |
| [Security and configuration](exchange-model-security-and-configuration.md) | RightCollection, RightCollectioncontent, Group, ApplicationLogSubscription, CustomConfiguration, Appearance, Typology, Common |
| [Exports only](exchange-model-export-only-entities.md) | AgendaEvent, ApplicationEvent, AgendaDaySummary, AgendaWeekSummary, Journal, ReportResult |

# Lusid.Sdk.Model.ProcessingGroupSchedule
A schedule line of a Processing Group: a date range plus tenor / roll / business-day conventions and holiday  calendars that generate the dates, or an explicit override set of dates, run at the line's times of day.  Modelled on the valuation schedule shape, without the bitemporal timeline fields.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EffectiveFrom** | [**DateTimeOrCutLabel**](DateTimeOrCutLabel.md) | The start of the date range over which the schedule is generated. | [optional] 
**EffectiveAt** | [**DateTimeOrCutLabel**](DateTimeOrCutLabel.md) | The end of the date range over which the schedule is generated. Optional: without it the line is open-ended  and runs until it is given an end. | [optional] 
**Tenor** | **string** | Tenor, e.g. \&quot;1D\&quot;, \&quot;1M\&quot;, used to generate the date schedule between EffectiveFrom and EffectiveAt. | [optional] 
**RollConvention** | **string** | When Tenor is \&quot;1M\&quot; or longer, the rule used to generate the date schedule, e.g. \&quot;EndOfMonth\&quot; or \&quot;1\&quot;. | [optional] 
**HolidayCalendars** | **List&lt;string&gt;** | The holiday calendar(s), by name, in the scope of the Processing Group, used when determining business days  for the schedule. Combined with HolidayCalendarIds. | [optional] 
**ScheduleDates** | **List&lt;string&gt;** | If given, the exact set of dates on which to execute. Overrides the generated schedule. On a line with  TimesOfDay a date-only entry runs at each time of day, and an entry with a time runs at that local time. | [optional] 
**BusinessDayConvention** | **string** | When Tenor is not \&quot;1D\&quot;, the convention (e.g. \&quot;MF\&quot;) used to roll dates that land on non-business days. | [optional] 
**VarTimeZone** | **string** | The IANA approved time zone (tzdb id, e.g. \&quot;Europe/London\&quot;) of the schedule, when given as the Processing  Group&#39;s single schedule: it is then the group&#39;s time zone. On a schedule line leave it empty and give the  time zone on the group. Optional. | [optional] 
**BusinessDayOffset** | **int?** | If given, the number of good business days (per the holiday calendars) added to each generated  date. Can be negative. For example, the 10th business day of each month is a \&quot;1M\&quot; tenor with an  \&quot;EndOfMonth\&quot; roll convention and a business day offset of 10. Not applied to explicit ScheduleDates, which run as given. | [optional] 
**DateExceptions** | **List&lt;string&gt;** | The date exceptions of the schedule, when given as the Processing Group&#39;s single schedule: they are then the  group&#39;s DateExceptions. On a schedule line leave them empty and give them on the group. | [optional] 
**TimesOfDay** | **List&lt;string&gt;** | The local times of day, as HH:mm in the TimeZone, at which the line runs on each of its dates, e.g.  [\&quot;13:00\&quot;, \&quot;15:00\&quot;]. Either every schedule line of a group has times of day or none does. | [optional] 
**NavProductionStage** | **string** | The NAV production stage the line&#39;s NAV points produce: Estimate, Candidate or Final. Defaults to Estimate.  Where two lines give the same NAV point, the more advanced stage applies. Available values: Estimate, Candidate, Final. | [optional] 
**HolidayCalendarIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) | The holiday calendar(s), by scope and code, used when determining business days for the schedule. A  calendar from any scope can be given. Combined with HolidayCalendars. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

DateTimeOrCutLabel effectiveFrom = "example effectiveFrom";
DateTimeOrCutLabel effectiveAt = "example effectiveAt";
string tenor = "example tenor";
string rollConvention = "example rollConvention";
List<string> holidayCalendars = new List<string>();
List<string> scheduleDates = new List<string>();
string businessDayConvention = "example businessDayConvention";
string varTimeZone = "example varTimeZone";
List<string> dateExceptions = new List<string>();
List<string> timesOfDay = new List<string>();
string navProductionStage = "example navProductionStage";
List<ResourceId> holidayCalendarIds = new List<ResourceId>();

ProcessingGroupSchedule processingGroupScheduleInstance = new ProcessingGroupSchedule(
    effectiveFrom: effectiveFrom,
    effectiveAt: effectiveAt,
    tenor: tenor,
    rollConvention: rollConvention,
    holidayCalendars: holidayCalendars,
    scheduleDates: scheduleDates,
    businessDayConvention: businessDayConvention,
    varTimeZone: varTimeZone,
    businessDayOffset: businessDayOffset,
    dateExceptions: dateExceptions,
    timesOfDay: timesOfDay,
    navProductionStage: navProductionStage,
    holidayCalendarIds: holidayCalendarIds);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

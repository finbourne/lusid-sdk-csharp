# Lusid.Sdk.Model.ProcessingGroupNavPoint
One NAV point of a Processing Group with the members due at it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NavPoint** | **DateTimeOffset** | The instant of the NAV point (UTC). | [optional] 
**LocalDateTime** | **string** | The local date-time of the NAV point in the Processing Group&#39;s time zone (yyyy-MM-ddTHH:mm), or the UTC date-time for a group without times of day. | [optional] 
**NavProductionStage** | **string** | The NAV production stage the NAV point produces: Estimate, Candidate or Final. | [optional] 
**ValuationDate** | **string** | The valuation date of the NAV point: its local date in the Processing Group&#39;s time zone (yyyy-MM-dd). | [optional] 
**PreviousBusinessDate** | **string** | The business day before the valuation date (yyyy-MM-dd), by the holiday calendars of the schedule lines that give the NAV point (every line&#39;s for an extra NAV point or a member Add). Weekends are not business days. | [optional] 
**Members** | [**List&lt;ProcessingGroupNavPointMember&gt;**](ProcessingGroupNavPointMember.md) | The members due at the NAV point: the fund list resolved at the point, less the list exception filter, less funds whose inception date is after the point, less member Removes, plus member Adds. Only funds the caller can read are returned. Can be empty. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string localDateTime = "example localDateTime";
string navProductionStage = "example navProductionStage";
string valuationDate = "example valuationDate";
string previousBusinessDate = "example previousBusinessDate";
List<ProcessingGroupNavPointMember> members = new List<ProcessingGroupNavPointMember>();

ProcessingGroupNavPoint processingGroupNavPointInstance = new ProcessingGroupNavPoint(
    navPoint: navPoint,
    localDateTime: localDateTime,
    navProductionStage: navProductionStage,
    valuationDate: valuationDate,
    previousBusinessDate: previousBusinessDate,
    members: members);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

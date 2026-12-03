# Lusid.Sdk.Model.ProcessingGroupExtraNavPoint
A one-off NAV point of a Processing Group, in addition to its schedule lines.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**LocalDateTime** | **string** | The local date-time of the NAV point, as yyyy-MM-ddTHH:mm in the group&#39;s time zone on a group with  TimesOfDay, or the date (yyyy-MM-dd, run at UTC midnight) on a group without. | 
**NavProductionStage** | **string** | The NAV production stage the point produces: Estimate, Candidate or Final. Defaults to Estimate. Available values: Estimate, Candidate, Final. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string localDateTime = "localDateTime";
string navProductionStage = "example navProductionStage";

ProcessingGroupExtraNavPoint processingGroupExtraNavPointInstance = new ProcessingGroupExtraNavPoint(
    localDateTime: localDateTime,
    navProductionStage: navProductionStage);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

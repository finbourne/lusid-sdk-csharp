# Lusid.Sdk.Model.ProcessingGroupMemberOverride
A member override of a Processing Group: for one fund and NAV type, an extra NAV point (Add) or a NAV point the  member is left out of (Remove), at a local date and optional time in the group's time zone.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FundScope** | **string** | The scope of the fund. | 
**FundCode** | **string** | The code of the fund. | 
**NavTypeCode** | **string** | The code of the fund&#39;s NAV type, e.g. Official. Together with the fund it is the member. | 
**LocalDate** | **string** | The local date (yyyy-MM-dd) in the group&#39;s time zone. | 
**LocalTime** | **string** | The local time (HH:mm) in the group&#39;s time zone. Required for an Add on a group with times of day. Without it a  Remove leaves the member out at every NAV point on the local date; a group without times of day takes no time. | [optional] 
**Action** | **string** | Add (the member gets an extra NAV point, at which only the members added there are due) or Remove (the member  is left out; the point must be scheduled). Available values: Add, Remove. | 
**NavProductionStage** | **string** | The NAV production stage an Add&#39;s NAV point produces: Estimate, Candidate or Final. Defaults to Estimate. Only an  Add takes one. Available values: Estimate, Candidate, Final. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string fundScope = "fundScope";
string fundCode = "fundCode";
string navTypeCode = "navTypeCode";
string localDate = "localDate";
string localTime = "example localTime";
string action = "action";
string navProductionStage = "example navProductionStage";

ProcessingGroupMemberOverride processingGroupMemberOverrideInstance = new ProcessingGroupMemberOverride(
    fundScope: fundScope,
    fundCode: fundCode,
    navTypeCode: navTypeCode,
    localDate: localDate,
    localTime: localTime,
    action: action,
    navProductionStage: navProductionStage);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

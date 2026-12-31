# Lusid.Sdk.Model.AmortisationRecognitionSchedule
The points at which a portfolio recognises the amortisation its holdings accrue. Between two of them a holding  keeps the amortised cost of the last one, and what it has accrued since is reported as unrecognised. A disposal  recognises what the units disposed of had accrued. A schedule applies from the effective date it is set at, and  a later change leaves the recognition dates before it as they were.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Frequency** | **string** | Available values: Continuous, Daily, Weekly, Fortnightly, Monthly, Quarterly, SemiAnnual, Annual, DisposalOnly. | [optional] 
**ReferenceDay** | **string** | Available values: Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday. | [optional] 
**YearEndMonth** | **int?** |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string frequency = "example frequency";
string referenceDay = "example referenceDay";

AmortisationRecognitionSchedule amortisationRecognitionScheduleInstance = new AmortisationRecognitionSchedule(
    frequency: frequency,
    referenceDay: referenceDay,
    yearEndMonth: yearEndMonth);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

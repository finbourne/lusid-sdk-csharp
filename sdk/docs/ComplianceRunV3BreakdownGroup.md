# Lusid.Sdk.Model.ComplianceRunV3BreakdownGroup
One group of a V3 compliance rule breakdown, its figures, its limits and its items.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**GroupKey** | **string** |  | [optional] 
**Group** | **Dictionary&lt;string, string&gt;** |  | [optional] 
**Outcome** | **string** | Available values: Success, Warning, Failure, MissingData, Errored. | [optional] 
**Description** | **string** |  | [optional] 
**Value** | **decimal?** |  | [optional] 
**Numerator** | **decimal?** |  | [optional] 
**Denominator** | **decimal?** |  | [optional] 
**Limits** | [**List&lt;ComplianceRunV3BreakdownLimit&gt;**](ComplianceRunV3BreakdownLimit.md) |  | [optional] 
**MissingData** | **List&lt;string&gt;** |  | [optional] 
**Items** | [**List&lt;ComplianceRunV3BreakdownItem&gt;**](ComplianceRunV3BreakdownItem.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string groupKey = "example groupKey";
Dictionary<string, string> group = new Dictionary<string, string>();
string outcome = "example outcome";
string description = "example description";
List<ComplianceRunV3BreakdownLimit> limits = new List<ComplianceRunV3BreakdownLimit>();
List<string> missingData = new List<string>();
List<ComplianceRunV3BreakdownItem> items = new List<ComplianceRunV3BreakdownItem>();

ComplianceRunV3BreakdownGroup complianceRunV3BreakdownGroupInstance = new ComplianceRunV3BreakdownGroup(
    groupKey: groupKey,
    group: group,
    outcome: outcome,
    description: description,
    value: value,
    numerator: numerator,
    denominator: denominator,
    limits: limits,
    missingData: missingData,
    items: items);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

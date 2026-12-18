# Lusid.Sdk.Model.ComplianceRunV3BreakdownAdvancedFilterGroup
One group of a V3 compliance rule's advanced filter, its figure, and whether its items were kept.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Group** | **Dictionary&lt;string, string&gt;** |  | [optional] 
**Value** | **decimal?** |  | [optional] 
**Limits** | [**List&lt;ComplianceRunV3BreakdownLimit&gt;**](ComplianceRunV3BreakdownLimit.md) |  | [optional] 
**Kept** | **bool** |  | [optional] 
**Description** | **string** |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

Dictionary<string, string> group = new Dictionary<string, string>();
List<ComplianceRunV3BreakdownLimit> limits = new List<ComplianceRunV3BreakdownLimit>();
bool kept = //"True";
string description = "example description";

ComplianceRunV3BreakdownAdvancedFilterGroup complianceRunV3BreakdownAdvancedFilterGroupInstance = new ComplianceRunV3BreakdownAdvancedFilterGroup(
    group: group,
    value: value,
    limits: limits,
    kept: kept,
    description: description);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

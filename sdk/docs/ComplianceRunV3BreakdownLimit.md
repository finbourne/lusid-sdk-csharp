# Lusid.Sdk.Model.ComplianceRunV3BreakdownLimit
One threshold on one side of a V3 compliance rule's check, and whether a value is within it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Level** | **string** | Available values: HardFailure, SoftFailure, HardWarning, SoftWarning. | [optional] 
**Side** | **string** | Available values: Upper, Lower. | [optional] 
**Value** | **decimal?** |  | [optional] 
**Inclusive** | **bool** |  | [optional] 
**Source** | **string** |  | [optional] 
**WithinLimit** | **bool?** |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string level = "example level";
string side = "example side";
bool inclusive = //"True";
string source = "example source";
bool? withinLimit = //"True";

ComplianceRunV3BreakdownLimit complianceRunV3BreakdownLimitInstance = new ComplianceRunV3BreakdownLimit(
    level: level,
    side: side,
    value: value,
    inclusive: inclusive,
    source: source,
    withinLimit: withinLimit);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

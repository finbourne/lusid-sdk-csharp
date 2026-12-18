# Lusid.Sdk.Model.ComplianceRuleV3CheckLimit
A limit the measured value must not pass: its value, whether a value landing exactly on it satisfies it, and an  optional property to read the value from.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Value** | **decimal** |  | 
**Inclusive** | **bool** |  | 
**Property** | **string** |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;
decimal value = "value";

bool inclusive = //"True";
string property = "example property";

ComplianceRuleV3CheckLimit complianceRuleV3CheckLimitInstance = new ComplianceRuleV3CheckLimit(
    value: value,
    inclusive: inclusive,
    property: property);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

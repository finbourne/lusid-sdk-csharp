# Lusid.Sdk.Model.ComplianceRuleV3ComputedFilterCheck
The limits a computed filter's measure is checked against: an optional upper limit, an optional lower limit, and the  unit both are expressed in.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Unit** | **string** | Available values: Absolute, Percentage. | 
**Upper** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] 
**Lower** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string unit = "unit";
ComplianceRuleV3CheckLimit? upper = new ComplianceRuleV3CheckLimit();

ComplianceRuleV3CheckLimit? lower = new ComplianceRuleV3CheckLimit();


ComplianceRuleV3ComputedFilterCheck complianceRuleV3ComputedFilterCheckInstance = new ComplianceRuleV3ComputedFilterCheck(
    unit: unit,
    upper: upper,
    lower: lower);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

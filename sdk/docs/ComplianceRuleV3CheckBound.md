# Lusid.Sdk.Model.ComplianceRuleV3CheckBound
A single bound of a check: at most one failure limit (hard or soft) and at most one warning limit (hard or soft),  and at least one limit. Breaching a failure limit fails the group and breaching only a warning limit warns it.  Hard and soft do not change the outcome: they tag the breach.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**HardFailure** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] 
**SoftFailure** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] 
**HardWarning** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] 
**SoftWarning** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ComplianceRuleV3CheckLimit? hardFailure = new ComplianceRuleV3CheckLimit();

ComplianceRuleV3CheckLimit? softFailure = new ComplianceRuleV3CheckLimit();

ComplianceRuleV3CheckLimit? hardWarning = new ComplianceRuleV3CheckLimit();

ComplianceRuleV3CheckLimit? softWarning = new ComplianceRuleV3CheckLimit();


ComplianceRuleV3CheckBound complianceRuleV3CheckBoundInstance = new ComplianceRuleV3CheckBound(
    hardFailure: hardFailure,
    softFailure: softFailure,
    hardWarning: hardWarning,
    softWarning: softWarning);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

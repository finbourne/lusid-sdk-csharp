# Lusid.Sdk.Model.SettlementConfigurationTolerance

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AbsoluteAmount** | **decimal?** | The largest difference tolerated, as an amount in the settlement currency. Must not be negative. | [optional] 
**Percentage** | **decimal?** | The largest difference tolerated, as a fraction of the amount due, so that 0.0001 is 0.01%. Must be between 0 and 1. | [optional] 
**DifferenceMovementName** | **string** | The movement name on the journal entry line that books a difference within the tolerance. Required if either the absolute amount or the percentage is greater than zero. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string differenceMovementName = "example differenceMovementName";

SettlementConfigurationTolerance settlementConfigurationToleranceInstance = new SettlementConfigurationTolerance(
    absoluteAmount: absoluteAmount,
    percentage: percentage,
    differenceMovementName: differenceMovementName);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

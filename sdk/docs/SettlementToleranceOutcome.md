# Lusid.Sdk.Model.SettlementToleranceOutcome
How a settlement instruction compared with the settlement tolerance in force on its leg.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ToleranceDifference** | **decimal** | The instruction&#39;s amount less the leg&#39;s open balance before it, in the leg&#39;s settlement currency. For a strategy-tagged transaction, the whole instruction less the whole open balance. | [optional] 
**Direction** | **string** | &#39;Shortfall&#39; when less cash moved than was owed, &#39;Excess&#39; when more did. Empty when the difference is zero. Available values: Shortfall, Excess. | [optional] 
**Reason** | **string** | &#39;WithinTolerance&#39; when the instruction closed the leg, exactly or within the tolerance, &#39;AboveTolerance&#39; when the difference is above the tolerance and the leg stays open, &#39;NotApplied&#39; when the instruction does not apply the tolerance, or &#39;ZeroTolerance&#39; when the tolerance in force allows no difference. A strategy&#39;s part of an instruction that matches the whole but not its own leg, by rounding, reads &#39;NotApplied&#39; or &#39;ZeroTolerance&#39;. Available values: WithinTolerance, AboveTolerance, NotApplied, ZeroTolerance. | [optional] 
**ThresholdAmount** | **decimal** | The largest difference the tolerance allows on the leg, in the leg&#39;s settlement currency. For a percentage, the percentage of the leg&#39;s full contractual amount. When both limits are set, the lower of the two. | [optional] 
**ThresholdBasis** | **string** | The limit that binds, which is the lower of the two when both are set: &#39;Absolute&#39; or &#39;Percentage&#39;. Available values: Absolute, Percentage. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;
decimal? toleranceDifference = "example toleranceDifference";
string direction = "example direction";
string reason = "example reason";decimal? thresholdAmount = "example thresholdAmount";
string thresholdBasis = "example thresholdBasis";

SettlementToleranceOutcome settlementToleranceOutcomeInstance = new SettlementToleranceOutcome(
    toleranceDifference: toleranceDifference,
    direction: direction,
    reason: reason,
    thresholdAmount: thresholdAmount,
    thresholdBasis: thresholdBasis);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.PricingMethodologyOverrideTier
The stored spread tier a fund manager chose to swing a valuation point's dealing price by.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TierIndex** | **int** | The tier&#39;s position, counted from zero, among the outflow tiers for a Bid decision or the inflow tiers for an Offer decision, on the pricing methodology in force at the valuation point. | 
**LowerBoundExclusive** | **decimal** | The tier&#39;s lower bound when the decision was taken. | 
**UpperBoundInclusive** | **decimal?** | The tier&#39;s upper bound when the decision was taken. Absent for an unbounded tier. | [optional] 
**Bps** | **decimal** | The tier&#39;s spread when the decision was taken, in basis points. | 

```csharp
using Lusid.Sdk.Model;
using System;
decimal lowerBoundExclusive = "lowerBoundExclusive";
decimal bps = "bps";


PricingMethodologyOverrideTier pricingMethodologyOverrideTierInstance = new PricingMethodologyOverrideTier(
    tierIndex: tierIndex,
    lowerBoundExclusive: lowerBoundExclusive,
    upperBoundInclusive: upperBoundInclusive,
    bps: bps);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

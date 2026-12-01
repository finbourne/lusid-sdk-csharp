# Lusid.Sdk.Model.SwingSpreadApplied
The stored spread applied to a share class's baseline price and the tier it came from.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Bps** | **decimal** | The spread applied, in basis points. | 
**TierMatched** | [**SwingSpreadTierBounds**](SwingSpreadTierBounds.md) |  | 
**Measure** | **decimal?** | For a DilutionOfNav basis, the dilution of NAV the tier was matched on, as a percentage of the previous valuation point&#39;s NAV. Absent for the other bases, whose measure is the audit&#39;s netCashflow or netCashflowPctOfNav, and under an override that chose its tier. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;
decimal bps = "bps";

SwingSpreadTierBounds tierMatched = new SwingSpreadTierBounds();

SwingSpreadApplied swingSpreadAppliedInstance = new SwingSpreadApplied(
    bps: bps,
    tierMatched: tierMatched,
    measure: measure);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

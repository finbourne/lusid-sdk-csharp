# Lusid.Sdk.Model.ClosedPeriodCutOffs

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AsAtClosed** | **DateTimeOffset** | The asAt closed datetime for the Closed Period | [optional] 
**HoldingsAsAtClosedOverride** | **DateTimeOffset?** | The optional AsAtClosed Override to use for building holdings in the Closed Period. If not specified, the AsAtClosed on the Closed Period will be used. | [optional] 
**ValuationAsAtClosedOverride** | **DateTimeOffset?** | The optional AsAtClosed Override to use for performing valuations in the Closed Period. If not specified, the AsAtClosed on the Closed Period will be used. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;


ClosedPeriodCutOffs closedPeriodCutOffsInstance = new ClosedPeriodCutOffs(
    asAtClosed: asAtClosed,
    holdingsAsAtClosedOverride: holdingsAsAtClosedOverride,
    valuationAsAtClosedOverride: valuationAsAtClosedOverride);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

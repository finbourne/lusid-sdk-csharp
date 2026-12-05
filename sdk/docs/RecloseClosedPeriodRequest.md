# Lusid.Sdk.Model.RecloseClosedPeriodRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AsAtClosed** | **DateTimeOffset** | The new asAt closed datetime for the Closed Period. It must not be earlier than the current one, nor later than the latest asAt in LUSID. | 
**HoldingsAsAtClosedOverride** | **DateTimeOffset?** | The new AsAtClosed Override to use for building holdings in the Closed Period. If not specified, holdings use the AsAtClosed. The cut-off holdings read at must not move earlier, so leaving out an existing override is only valid if the AsAtClosed covers it. | [optional] 
**ValuationAsAtClosedOverride** | **DateTimeOffset?** | The new AsAtClosed Override to use for performing valuations in the Closed Period. If not specified, valuations use the AsAtClosed. The cut-off valuations read at must not move earlier, so leaving out an existing override is only valid if the AsAtClosed covers it. | [optional] 
**Reason** | **string** | An optional reason for the re-close, stored on every version of every Closed Period it changes. | [optional] 
**Preview** | **bool** | When true, returns the changes the re-close would make without making them. Defaults to false. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string reason = "example reason";
bool preview = //"True";

RecloseClosedPeriodRequest recloseClosedPeriodRequestInstance = new RecloseClosedPeriodRequest(
    asAtClosed: asAtClosed,
    holdingsAsAtClosedOverride: holdingsAsAtClosedOverride,
    valuationAsAtClosedOverride: valuationAsAtClosedOverride,
    reason: reason,
    preview: preview);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

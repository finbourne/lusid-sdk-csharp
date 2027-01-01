# Lusid.Sdk.Model.TaxTakeOnSignOffRequest
A request to sign off a chargeable gains take-on: the take-on date and the asAt of the reconciliation that was read.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EffectiveAt** | **DateTimeOffset** | The take-on date to sign off. | 
**AsAt** | **DateTimeOffset** | The asAt of the reconciliation that was read and is being signed off, as returned by GetTaxTakeOnReconciliation. | 

```csharp
using Lusid.Sdk.Model;
using System;


TaxTakeOnSignOffRequest taxTakeOnSignOffRequestInstance = new TaxTakeOnSignOffRequest(
    effectiveAt: effectiveAt,
    asAt: asAt);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

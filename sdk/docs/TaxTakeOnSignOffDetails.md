# Lusid.Sdk.Model.TaxTakeOnSignOffDetails
The sign-off of a chargeable gains take-on: who signed it off, when, and the reconciliation they signed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**SignedOffBy** | **string** | The identifier of the user who signed the take-on off. | [optional] 
**SignedOffAt** | **DateTimeOffset** | The datetime the take-on was signed off. | [optional] 
**TakeOnDate** | **DateTimeOffset** | The take-on date that was signed off. While the sign-off is in force, no set holdings, adjust holdings or cancellation of either dated on or before it is accepted on a locked portfolio. | [optional] 
**ReconciliationAsAt** | **DateTimeOffset** | The asAt of the reconciliation that was signed off. | [optional] 
**Summary** | [**TaxTakeOnCheckSummary**](TaxTakeOnCheckSummary.md) |  | [optional] 
**LockedFunds** | [**List&lt;ResourceId&gt;**](ResourceId.md) | The scope and code of each fund whose portfolios the sign-off locks: the fund itself and, for a company, each member fund within its return. Every portfolio of each fund is locked, the fund&#39;s own portfolios as well as those its tax figures are read from. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string signedOffBy = "example signedOffBy";
TaxTakeOnCheckSummary? summary = new TaxTakeOnCheckSummary();

List<ResourceId> lockedFunds = new List<ResourceId>();

TaxTakeOnSignOffDetails taxTakeOnSignOffDetailsInstance = new TaxTakeOnSignOffDetails(
    signedOffBy: signedOffBy,
    signedOffAt: signedOffAt,
    takeOnDate: takeOnDate,
    reconciliationAsAt: reconciliationAsAt,
    summary: summary,
    lockedFunds: lockedFunds);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

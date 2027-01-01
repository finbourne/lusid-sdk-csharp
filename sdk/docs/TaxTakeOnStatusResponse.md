# Lusid.Sdk.Model.TaxTakeOnStatusResponse
How far the chargeable gains take-on of a Fund or company has got, with the sign-off in force and the history of sign-offs and reopenings.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FundId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**State** | **string** | How far the take-on has got: NotStarted when no take-on record is loaded on or before the take-on date, Loaded when records are loaded and a check fails, Reconciled when no check fails and at least one passes, SignedOff when it has been signed off and not reopened. Available values: NotStarted, Loaded, Reconciled, SignedOff. | [optional] 
**TakeOnDate** | **DateTimeOffset** | The take-on date the status is for: the date that was signed off when the take-on is signed off, otherwise the effectiveAt of the request. | [optional] 
**AsAt** | **DateTimeOffset** | The asAt the status was read at. | [optional] 
**IsCompany** | **bool** | True when the Fund is a company, so the checks cover each of its member funds within the return. | [optional] 
**Summary** | [**TaxTakeOnCheckSummary**](TaxTakeOnCheckSummary.md) |  | [optional] 
**SignOff** | [**TaxTakeOnSignOffDetails**](TaxTakeOnSignOffDetails.md) |  | [optional] 
**History** | [**List&lt;TaxTakeOnHistoryEntry&gt;**](TaxTakeOnHistoryEntry.md) | Every sign-off and reopening of the take-on, oldest first, followed by a LockWithoutSignOff entry when portfolios are locked while no sign-off is in force. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId? fundId = new ResourceId();

string state = "example state";
bool isCompany = //"True";
TaxTakeOnCheckSummary? summary = new TaxTakeOnCheckSummary();

TaxTakeOnSignOffDetails? signOff = new TaxTakeOnSignOffDetails();

List<TaxTakeOnHistoryEntry> history = new List<TaxTakeOnHistoryEntry>();

TaxTakeOnStatusResponse taxTakeOnStatusResponseInstance = new TaxTakeOnStatusResponse(
    fundId: fundId,
    state: state,
    takeOnDate: takeOnDate,
    asAt: asAt,
    isCompany: isCompany,
    summary: summary,
    signOff: signOff,
    history: history);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

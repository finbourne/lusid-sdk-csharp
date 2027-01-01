# Lusid.Sdk.Model.TaxTakeOnHistoryEntry
One entry in the history of a chargeable gains take-on: a sign-off, a reopening, or a sign-off withdrawn as it was made.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Action** | **string** | SignOff, Reopen, Void for a sign-off that was withdrawn as it was made because the take-on records changed underneath it, or LockWithoutSignOff. A LockWithoutSignOff entry is always the last one and is not a recorded step: it reports that portfolios are locked while no sign-off is in force, as a sign-off or a reopening that failed part way leaves them. Sign the take-on off again to complete it, or reopen it to release them. | [optional] 
**By** | **string** | The identifier of the user who took the action. Absent on a LockWithoutSignOff entry. | [optional] 
**At** | **DateTimeOffset** | The datetime the action was taken. On a LockWithoutSignOff entry, the asAt the status was read at. | [optional] 
**TakeOnDate** | **DateTimeOffset** | The take-on date the action applied to. On a LockWithoutSignOff entry, the date the portfolios are locked up to. | [optional] 
**ReconciliationAsAt** | **DateTimeOffset?** | The asAt of the reconciliation that was signed off. Absent on a reopening. | [optional] 
**Reason** | **string** | The reason given for a reopening. On a LockWithoutSignOff entry, the portfolios that are locked and what to do. Absent on a sign-off. | [optional] 
**Summary** | [**TaxTakeOnCheckSummary**](TaxTakeOnCheckSummary.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string action = "example action";
string by = "example by";
string reason = "example reason";
TaxTakeOnCheckSummary? summary = new TaxTakeOnCheckSummary();


TaxTakeOnHistoryEntry taxTakeOnHistoryEntryInstance = new TaxTakeOnHistoryEntry(
    action: action,
    by: by,
    at: at,
    takeOnDate: takeOnDate,
    reconciliationAsAt: reconciliationAsAt,
    reason: reason,
    summary: summary);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

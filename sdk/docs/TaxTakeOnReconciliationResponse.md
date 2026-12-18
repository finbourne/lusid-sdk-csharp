# Lusid.Sdk.Model.TaxTakeOnReconciliationResponse
The reconciliation of a chargeable gains take-on: what LUSID holds against the take-on as loaded, one row for each check.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FundId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**EffectiveAt** | **DateTimeOffset** | The take-on date the reconciliation was read at. | [optional] 
**AsAt** | **DateTimeOffset** | The asAt the reconciliation was read at. | [optional] 
**IsCompany** | **bool** | True when the Fund is a company, so the checks cover each of its member funds within the return. | [optional] 
**Summary** | [**TaxTakeOnCheckSummary**](TaxTakeOnCheckSummary.md) |  | [optional] 
**Checks** | [**List&lt;TaxTakeOnCheckRow&gt;**](TaxTakeOnCheckRow.md) | The checks, one row for each item compared. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId? fundId = new ResourceId();

bool isCompany = //"True";
TaxTakeOnCheckSummary? summary = new TaxTakeOnCheckSummary();

List<TaxTakeOnCheckRow> checks = new List<TaxTakeOnCheckRow>();

TaxTakeOnReconciliationResponse taxTakeOnReconciliationResponseInstance = new TaxTakeOnReconciliationResponse(
    fundId: fundId,
    effectiveAt: effectiveAt,
    asAt: asAt,
    isCompany: isCompany,
    summary: summary,
    checks: checks);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

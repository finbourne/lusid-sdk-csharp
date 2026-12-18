# Lusid.Sdk.Model.TaxTakeOnCheckSummary
The number of take-on reconciliation checks by status.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Total** | **int** | The number of checks. | [optional] 
**Passed** | **int** | The number of checks whose two sides agree within tolerance. | [optional] 
**Failed** | **int** | The number of checks whose two sides differ by more than the tolerance. | [optional] 
**NotApplicable** | **int** | The number of checks that have nothing to compare, for example the indexation date of a record loaded without one. | [optional] 
**AllPassing** | **bool** | True when there is at least one passing check and no failing check. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

bool allPassing = //"True";

TaxTakeOnCheckSummary taxTakeOnCheckSummaryInstance = new TaxTakeOnCheckSummary(
    total: total,
    passed: passed,
    failed: failed,
    notApplicable: notApplicable,
    allPassing: allPassing);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

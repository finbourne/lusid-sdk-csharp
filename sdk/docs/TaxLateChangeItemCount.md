# Lusid.Sdk.Model.TaxLateChangeItemCount

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Level** | **string** | The level of the tax records. Available values: ReturnLine, Provision, PoolRecord, Holding, DisposalMatch, Classification. | 
**Added** | **int** | The number of items at this level known only as the records stand. | 
**Removed** | **int** | The number of items at this level known only when the return was finalised. | 
**Changed** | **int** | The number of items at this level whose figures differ. | 

```csharp
using Lusid.Sdk.Model;
using System;

string level = "level";

TaxLateChangeItemCount taxLateChangeItemCountInstance = new TaxLateChangeItemCount(
    level: level,
    added: added,
    removed: removed,
    changed: changed);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

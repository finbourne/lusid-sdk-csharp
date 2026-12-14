# Lusid.Sdk.Model.DeemedDisposalSelection
A deemed disposal definition a Valuation Point applies, and how its deemed disposals are kept once the Valuation Point is final.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Scope** | **string** | The scope of the deemed disposal definition. | 
**Code** | **string** | The code of the deemed disposal definition. | 
**Mode** | **string** | Defaults to &#39;Recalculate&#39;. How the deemed disposals of this definition are kept once the Valuation Point is final. &#39;Recalculate&#39; works them out again on every read, so a later correction reverses them and trues them up. &#39;Fixed&#39; keeps them as they were booked when the Valuation Point was made final. Available values: Recalculate, Fixed. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string scope = "scope";
string code = "code";
string mode = "example mode";

DeemedDisposalSelection deemedDisposalSelectionInstance = new DeemedDisposalSelection(
    scope: scope,
    code: code,
    mode: mode);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

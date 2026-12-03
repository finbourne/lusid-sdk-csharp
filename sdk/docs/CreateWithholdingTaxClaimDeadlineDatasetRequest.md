# Lusid.Sdk.Model.CreateWithholdingTaxClaimDeadlineDatasetRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Scope** | **string** | The scope of the claim deadline dataset to create. | 
**Code** | **string** | The code of the claim deadline dataset to create. Together with the scope this uniquely identifies the relational dataset definition that backs it. | 

```csharp
using Lusid.Sdk.Model;
using System;

string scope = "scope";
string code = "code";

CreateWithholdingTaxClaimDeadlineDatasetRequest createWithholdingTaxClaimDeadlineDatasetRequestInstance = new CreateWithholdingTaxClaimDeadlineDatasetRequest(
    scope: scope,
    code: code);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

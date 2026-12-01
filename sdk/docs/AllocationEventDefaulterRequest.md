# Lusid.Sdk.Model.AllocationEventDefaulterRequest
One line that defaulted on the call a Default names, as a request names it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CommitmentLineId** | **string** | The commitment line that defaulted. It must have been called on the defaulted call, have something outstanding on it, and not be defaulted on it already. | 
**Amount** | **decimal?** | The amount the line defaulted on, in the call currency: above zero and at most what the line still owes on the call. Absent means its whole outstanding. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string commitmentLineId = "commitmentLineId";

AllocationEventDefaulterRequest allocationEventDefaulterRequestInstance = new AllocationEventDefaulterRequest(
    commitmentLineId: commitmentLineId,
    amount: amount);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

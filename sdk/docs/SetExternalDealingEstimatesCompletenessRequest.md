# Lusid.Sdk.Model.SetExternalDealingEstimatesCompletenessRequest
A declaration that the external dealing estimates of the fund named in the route are complete, or not, at a dealing point, made without resending any of them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DealingPoint** | **DateTimeOffset** |  | 
**Complete** | **bool** |  | 
**SourceSystem** | **string** |  | [optional] 
**Reason** | **string** |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

bool complete = //"True";
string sourceSystem = "example sourceSystem";
string reason = "example reason";

SetExternalDealingEstimatesCompletenessRequest setExternalDealingEstimatesCompletenessRequestInstance = new SetExternalDealingEstimatesCompletenessRequest(
    dealingPoint: dealingPoint,
    complete: complete,
    sourceSystem: sourceSystem,
    reason: reason);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

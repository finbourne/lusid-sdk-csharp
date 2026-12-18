# Lusid.Sdk.Model.RecResultReviewingInstance
The instance whose review a result is in, or was last in: the instance in review.adoptedBy when the result is adopted, otherwise the result's own instance.  Always populated. It does not change when that instance locks.  List everything in an instance's review, its own results and those it adopted, by review.reviewingInstance.instanceId.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstanceId** | [**RecInstanceId**](RecInstanceId.md) |  | 
**AsAtInstantiated** | **DateTimeOffset** | The asAtInstantiated of that instance. Filterable and sortable. | 

```csharp
using Lusid.Sdk.Model;
using System;

RecInstanceId instanceId = new RecInstanceId();

RecResultReviewingInstance recResultReviewingInstanceInstance = new RecResultReviewingInstance(
    instanceId: instanceId,
    asAtInstantiated: asAtInstantiated);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

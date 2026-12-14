# Lusid.Sdk.Model.BatchReviewAdoptedRecResult
A result of an earlier instance that the batch item's instance has adopted, named by its id in its home instance.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RecResultId** | **string** | The result&#39;s id within its home instance, e.g. &#39;Holding-break-3&#39;. | 
**InstanceId** | [**RecInstanceId**](RecInstanceId.md) |  | 

```csharp
using Lusid.Sdk.Model;
using System;

string recResultId = "recResultId";
RecInstanceId instanceId = new RecInstanceId();

BatchReviewAdoptedRecResult batchReviewAdoptedRecResultInstance = new BatchReviewAdoptedRecResult(
    recResultId: recResultId,
    instanceId: instanceId);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

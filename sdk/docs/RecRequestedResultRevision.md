# Lusid.Sdk.Model.RecRequestedResultRevision
A result flagged for re-review as part of a Request Revisions decision.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RecResultId** | **string** | The id of the result to flag for re-review, as carried on the result itself, e.g. &#39;Holding-break-3&#39;. Resolved within the run this result set is for, or within instanceId when it is given. | 
**CommentText** | **string** | An optional per-result comment added to the result&#39;s user comments. | [optional] 
**InstanceId** | [**RecInstanceId**](RecInstanceId.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string recResultId = "recResultId";
string commentText = "example commentText";
RecInstanceId? instanceId = new RecInstanceId();


RecRequestedResultRevision recRequestedResultRevisionInstance = new RecRequestedResultRevision(
    recResultId: recResultId,
    commentText: commentText,
    instanceId: instanceId);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.SweepBlocksResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Values** | [**List&lt;ResourceId&gt;**](ResourceId.md) | The identifiers of blocks which have been successfully swept. | [optional] 
**Failed** | [**Dictionary&lt;string, ErrorDetail&gt;**](ErrorDetail.md) | The identifiers of blocks that could not be swept, along with the reasons. The errorDetails of each block has one entry for each reason, giving the type, scope and code of the entity the reason is about, the reason, and the value it refers to. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

List<ResourceId> values = new List<ResourceId>();
Dictionary<string, ErrorDetail> failed = new Dictionary<string, ErrorDetail>();

SweepBlocksResponse sweepBlocksResponseInstance = new SweepBlocksResponse(
    values: values,
    failed: failed);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.RecLinkedResultInstance
The home instance of a linked result, with its asAtInstantiated.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstanceId** | [**RecInstanceId**](RecInstanceId.md) |  | 
**AsAtInstantiated** | **DateTimeOffset** | The asAtInstantiated of the linked result&#39;s home instance, so the instance can be labelled without a lookup. | 

```csharp
using Lusid.Sdk.Model;
using System;

RecInstanceId instanceId = new RecInstanceId();

RecLinkedResultInstance recLinkedResultInstanceInstance = new RecLinkedResultInstance(
    instanceId: instanceId,
    asAtInstantiated: asAtInstantiated);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.CloseComplianceBreachesV3Request
Closes several compliance breaches, reporting the ones that could not be closed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ids** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | 
**Reason** | **string** |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

List<ResourceId> ids = new List<ResourceId>();
string reason = "example reason";

CloseComplianceBreachesV3Request closeComplianceBreachesV3RequestInstance = new CloseComplianceBreachesV3Request(
    ids: ids,
    reason: reason);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

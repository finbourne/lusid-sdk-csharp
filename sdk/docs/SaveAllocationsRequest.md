# Lusid.Sdk.Model.SaveAllocationsRequest
The request body for the SaveAllocations endpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Placements** | [**List&lt;PlacementAllocationsToSave&gt;**](PlacementAllocationsToSave.md) | The placements to save allocations for, each with the full set of allocations it is to hold. | 

```csharp
using Lusid.Sdk.Model;
using System;

List<PlacementAllocationsToSave> placements = new List<PlacementAllocationsToSave>();

SaveAllocationsRequest saveAllocationsRequestInstance = new SaveAllocationsRequest(
    placements: placements);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

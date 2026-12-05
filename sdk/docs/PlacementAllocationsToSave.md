# Lusid.Sdk.Model.PlacementAllocationsToSave
The allocations to save for one placement.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PlacementId** | [**ResourceId**](ResourceId.md) |  | 
**CancelAndCorrect** | **bool** | Whether allocations that already have booked transactions may be changed. When true they are saved like any  other and the transactions booked against the placement&#39;s allocations are cancelled, so a subsequent call to  BookTransactions books corrected ones. When false they are left untouched and reported as skipped.  Defaults to true. | [optional] 
**Allocations** | [**List&lt;AllocationRequest&gt;**](AllocationRequest.md) | The allocations to save, as RunAllocationService or RunAllocationServiceWithWeights returned them with any  changes made. Each has to name the placement. One whose identifier carries the \&quot;preview-\&quot; prefix of a dry  run is created under a new identifier; any other has to be an allocation the placement already has, and is  updated. An allocation given without a state has its state set from its quantity. The placement&#39;s  allocations that are not given are left as they are. | 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId placementId = new ResourceId();
bool cancelAndCorrect = //"True";
List<AllocationRequest> allocations = new List<AllocationRequest>();

PlacementAllocationsToSave placementAllocationsToSaveInstance = new PlacementAllocationsToSave(
    placementId: placementId,
    cancelAndCorrect: cancelAndCorrect,
    allocations: allocations);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

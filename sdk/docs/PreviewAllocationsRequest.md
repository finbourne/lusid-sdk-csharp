# Lusid.Sdk.Model.PreviewAllocationsRequest
The request body for the PreviewAllocations endpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BlockId** | [**ResourceId**](ResourceId.md) |  | 
**Quantity** | **decimal** | The quantity that would be placed, which has to be greater than zero. It is allocated as though a placement  of this quantity had been executed in full. | 
**PortfolioWeights** | [**List&lt;PortfolioWeight&gt;**](PortfolioWeight.md) | The portfolio weights that decide the allocation split between Portfolios. Give them only for a Block that  has no Orders, and leave them out for a Block that has Orders, which is allocated to those Orders.  Weights are relative to each other and are not required to sum to 1 or 100. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId blockId = new ResourceId();decimal quantity = "quantity";

List<PortfolioWeight> portfolioWeights = new List<PortfolioWeight>();

PreviewAllocationsRequest previewAllocationsRequestInstance = new PreviewAllocationsRequest(
    blockId: blockId,
    quantity: quantity,
    portfolioWeights: portfolioWeights);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

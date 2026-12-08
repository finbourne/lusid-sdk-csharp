# Lusid.Sdk.Model.AdditionalRecipeResultOfListAggregationBlock
The outcome of valuing the request under one additional recipe. Blocks are alternatives: join them to the  primary result by the groupBy key values, never by row position, and never add a metric across blocks.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Label** | **string** | The label of the requested element, or &#39;scope/code&#39; of its recipe when none was given. | [optional] 
**RecipeId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**Status** | **string** | &#39;Succeeded&#39; when the block holds a result, &#39;Failed&#39; when the recipe failed while running. Available values: Succeeded, Failed. | 
**Result** | [**ListAggregationBlock**](ListAggregationBlock.md) |  | [optional] 
**Failure** | [**AdditionalRecipeFailure**](AdditionalRecipeFailure.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string label = "example label";
ResourceId? recipeId = new ResourceId();

string status = "status";
ListAggregationBlock? result = new ListAggregationBlock();

AdditionalRecipeFailure? failure = new AdditionalRecipeFailure();


AdditionalRecipeResultOfListAggregationBlock additionalRecipeResultOfListAggregationBlockInstance = new AdditionalRecipeResultOfListAggregationBlock(
    label: label,
    recipeId: recipeId,
    status: status,
    result: result,
    failure: failure);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

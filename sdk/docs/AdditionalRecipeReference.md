# Lusid.Sdk.Model.AdditionalRecipeReference
A further recipe to value the same request under. Its result is one block of additionalResults.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RecipeId** | [**ResourceId**](ResourceId.md) |  | 
**Label** | **string** | An optional name for the block, unique within the request ignoring case. Starts with a letter and holds  letters, digits, underscores or hyphens. When omitted the block is labelled &#39;scope/code&#39;. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId recipeId = new ResourceId();
string label = "example label";

AdditionalRecipeReference additionalRecipeReferenceInstance = new AdditionalRecipeReference(
    recipeId: recipeId,
    label: label);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

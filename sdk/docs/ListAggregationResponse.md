# Lusid.Sdk.Model.ListAggregationResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AggregationEffectiveAt** | **DateTimeOffset** |  | [optional] 
**AggregationAsAt** | **DateTimeOffset** |  | [optional] 
**Href** | **string** |  | [optional] 
**Data** | **List&lt;Dictionary&lt;string, Object&gt;&gt;** |  | [optional] 
**AggregationCurrency** | **string** |  | [optional] 
**DataSchema** | [**ResultDataSchema**](ResultDataSchema.md) |  | [optional] 
**AggregationFailures** | [**List&lt;AggregationMeasureFailureDetail&gt;**](AggregationMeasureFailureDetail.md) |  | [optional] 
**RecipeId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**ScenarioDiagnostics** | [**ScenarioDiagnostics**](ScenarioDiagnostics.md) |  | [optional] 
**RecipeProvenance** | [**RecipeProvenance**](RecipeProvenance.md) |  | [optional] 
**Warnings** | [**List&lt;Warning&gt;**](Warning.md) |  | [optional] 
**Links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] 
**AdditionalResults** | [**List&lt;AdditionalRecipeResultOfListAggregationBlock&gt;**](AdditionalRecipeResultOfListAggregationBlock.md) | One entry per element of the request&#39;s additionalRecipes, in request order. Absent when none was requested.  Blocks are alternatives: join them by the groupBy key values and never by row position. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string href = "example href";
List<Dictionary<string, Object>> data = new List<Dictionary<string, Object>>();
string aggregationCurrency = "example aggregationCurrency";
ResultDataSchema? dataSchema = new ResultDataSchema();

List<AggregationMeasureFailureDetail> aggregationFailures = new List<AggregationMeasureFailureDetail>();
ResourceId? recipeId = new ResourceId();

ScenarioDiagnostics? scenarioDiagnostics = new ScenarioDiagnostics();

RecipeProvenance? recipeProvenance = new RecipeProvenance();

List<Warning> warnings = new List<Warning>();
List<Link> links = new List<Link>();
List<AdditionalRecipeResultOfListAggregationBlock> additionalResults = new List<AdditionalRecipeResultOfListAggregationBlock>();

ListAggregationResponse listAggregationResponseInstance = new ListAggregationResponse(
    aggregationEffectiveAt: aggregationEffectiveAt,
    aggregationAsAt: aggregationAsAt,
    href: href,
    data: data,
    aggregationCurrency: aggregationCurrency,
    dataSchema: dataSchema,
    aggregationFailures: aggregationFailures,
    recipeId: recipeId,
    scenarioDiagnostics: scenarioDiagnostics,
    recipeProvenance: recipeProvenance,
    warnings: warnings,
    links: links,
    additionalResults: additionalResults);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

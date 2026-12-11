# Lusid.Sdk.Model.RunStandardComplianceV3Request
A request for a Standard run: each of the given portfolios evaluated on its own against the V3 compliance rules  attached to it, valuing holdings with the supplied recipe, and each portfolio's result saved. A PreTrade run also  includes each portfolio's live order flow.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PortfolioIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | 
**RecipeId** | [**ResourceId**](ResourceId.md) |  | 
**EvaluationEffectiveAt** | **DateTimeOffset?** |  | [optional] 
**EvaluationAsAt** | **DateTimeOffset?** |  | [optional] 
**Schedule** | **string** | Available values: PreTrade, PostTrade. | 
**RunScope** | **string** |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

List<ResourceId> portfolioIds = new List<ResourceId>();
ResourceId recipeId = new ResourceId();
string schedule = "schedule";
string runScope = "example runScope";

RunStandardComplianceV3Request runStandardComplianceV3RequestInstance = new RunStandardComplianceV3Request(
    portfolioIds: portfolioIds,
    recipeId: recipeId,
    evaluationEffectiveAt: evaluationEffectiveAt,
    evaluationAsAt: evaluationAsAt,
    schedule: schedule,
    runScope: runScope);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

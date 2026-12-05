# Lusid.Sdk.Model.RunComplianceV3Request
A request for a Test run: the given V3 compliance rules evaluated against each of the given portfolios on its own,  valuing holdings with the supplied recipe, and each portfolio's result saved. A PreTrade run also includes each  portfolio's live order flow.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RuleIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | 
**PortfolioIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | 
**RecipeId** | [**ResourceId**](ResourceId.md) |  | 
**EvaluationEffectiveAt** | **DateTimeOffset?** |  | [optional] 
**EvaluationAsAt** | **DateTimeOffset?** |  | [optional] 
**Schedule** | **string** | Available values: PreTrade, PostTrade. | 
**RunScope** | **string** |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

List<ResourceId> ruleIds = new List<ResourceId>();
List<ResourceId> portfolioIds = new List<ResourceId>();
ResourceId recipeId = new ResourceId();
string schedule = "schedule";
string runScope = "example runScope";

RunComplianceV3Request runComplianceV3RequestInstance = new RunComplianceV3Request(
    ruleIds: ruleIds,
    portfolioIds: portfolioIds,
    recipeId: recipeId,
    evaluationEffectiveAt: evaluationEffectiveAt,
    evaluationAsAt: evaluationAsAt,
    schedule: schedule,
    runScope: runScope);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

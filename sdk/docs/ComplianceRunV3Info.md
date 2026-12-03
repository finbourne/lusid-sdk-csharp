# Lusid.Sdk.Model.ComplianceRunV3Info
A saved V3 compliance run: what it was asked to evaluate, where it is in its lifecycle, and the outcome of each  portfolio whose result has been saved.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**RunType** | **string** | Available values: Standard, Test. | [optional] 
**Schedule** | **string** | Available values: PreTrade, PostTrade. | [optional] 
**PortfolioIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [optional] 
**RuleIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [optional] 
**RuleGroupIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [optional] 
**EvaluationEffectiveAt** | **DateTimeOffset** |  | [optional] 
**EvaluationAsAt** | **DateTimeOffset** |  | [optional] 
**DefaultRecipeId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**InstigatedAt** | **DateTimeOffset** |  | [optional] 
**InstigatedBy** | **string** |  | [optional] 
**CompletedAt** | **DateTimeOffset?** |  | [optional] 
**Status** | **string** | Available values: Pending, Running, Completed, Errored, Incomplete. | [optional] 
**StatusReason** | **string** |  | [optional] 
**PortfolioOutcomes** | [**List&lt;ComplianceRunV3PortfolioOutcome&gt;**](ComplianceRunV3PortfolioOutcome.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId? id = new ResourceId();

string runType = "example runType";
string schedule = "example schedule";
List<ResourceId> portfolioIds = new List<ResourceId>();
List<ResourceId> ruleIds = new List<ResourceId>();
List<ResourceId> ruleGroupIds = new List<ResourceId>();
ResourceId? defaultRecipeId = new ResourceId();

string instigatedBy = "example instigatedBy";
string status = "example status";
string statusReason = "example statusReason";
List<ComplianceRunV3PortfolioOutcome> portfolioOutcomes = new List<ComplianceRunV3PortfolioOutcome>();

ComplianceRunV3Info complianceRunV3InfoInstance = new ComplianceRunV3Info(
    id: id,
    runType: runType,
    schedule: schedule,
    portfolioIds: portfolioIds,
    ruleIds: ruleIds,
    ruleGroupIds: ruleGroupIds,
    evaluationEffectiveAt: evaluationEffectiveAt,
    evaluationAsAt: evaluationAsAt,
    defaultRecipeId: defaultRecipeId,
    instigatedAt: instigatedAt,
    instigatedBy: instigatedBy,
    completedAt: completedAt,
    status: status,
    statusReason: statusReason,
    portfolioOutcomes: portfolioOutcomes);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

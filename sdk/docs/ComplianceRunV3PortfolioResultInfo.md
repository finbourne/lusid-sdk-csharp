# Lusid.Sdk.Model.ComplianceRunV3PortfolioResultInfo
A saved V3 compliance run's result for one portfolio: the portfolio's outcome and the result of each rule  evaluated. It carries the run's type, schedule and evaluation datetimes so results can be searched without the run.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**RunId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**PortfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**RunType** | **string** | Available values: Standard, Test. | [optional] 
**Schedule** | **string** | Available values: PreTrade, PostTrade. | [optional] 
**EvaluationEffectiveAt** | **DateTimeOffset** |  | [optional] 
**EvaluationAsAt** | **DateTimeOffset** |  | [optional] 
**InstigatedAt** | **DateTimeOffset** |  | [optional] 
**Outcome** | **string** | Available values: Success, Warning, Failure, MissingData, Errored. | [optional] 
**ErrorReason** | **string** |  | [optional] 
**RuleResults** | [**List&lt;ComplianceRunV3PortfolioRuleResult&gt;**](ComplianceRunV3PortfolioRuleResult.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId? id = new ResourceId();

ResourceId? runId = new ResourceId();

ResourceId? portfolioId = new ResourceId();

string runType = "example runType";
string schedule = "example schedule";
string outcome = "example outcome";
string errorReason = "example errorReason";
List<ComplianceRunV3PortfolioRuleResult> ruleResults = new List<ComplianceRunV3PortfolioRuleResult>();

ComplianceRunV3PortfolioResultInfo complianceRunV3PortfolioResultInfoInstance = new ComplianceRunV3PortfolioResultInfo(
    id: id,
    runId: runId,
    portfolioId: portfolioId,
    runType: runType,
    schedule: schedule,
    evaluationEffectiveAt: evaluationEffectiveAt,
    evaluationAsAt: evaluationAsAt,
    instigatedAt: instigatedAt,
    outcome: outcome,
    errorReason: errorReason,
    ruleResults: ruleResults);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.ComplianceRunV3PortfolioRuleResult
One rule's result within a saved portfolio result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RuleId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**ErrorReason** | **string** |  | [optional] 
**SuccessfulGroupCount** | **int** |  | [optional] 
**Description** | **string** |  | [optional] 
**GroupResults** | [**List&lt;ComplianceRunV3PortfolioGroupResult&gt;**](ComplianceRunV3PortfolioGroupResult.md) |  | [optional] 
**AttachedDirectly** | **bool** |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId? ruleId = new ResourceId();

string errorReason = "example errorReason";
string description = "example description";
List<ComplianceRunV3PortfolioGroupResult> groupResults = new List<ComplianceRunV3PortfolioGroupResult>();
bool attachedDirectly = //"True";

ComplianceRunV3PortfolioRuleResult complianceRunV3PortfolioRuleResultInstance = new ComplianceRunV3PortfolioRuleResult(
    ruleId: ruleId,
    errorReason: errorReason,
    successfulGroupCount: successfulGroupCount,
    description: description,
    groupResults: groupResults,
    attachedDirectly: attachedDirectly);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

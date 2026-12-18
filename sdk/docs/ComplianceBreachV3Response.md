# Lusid.Sdk.Model.ComplianceBreachV3Response
A post-trade compliance breach as returned by the API: one episode of a V3 compliance rule breaching for one  portfolio and one group of the rule's grouping, from the instant it was first raised, with every run that has seen it, oldest first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**RuleId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**PortfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**Group** | **string** |  | [optional] 
**Type** | **string** | Available values: Warning, Failure. | [optional] 
**BreachedLimitLevels** | **List&lt;string&gt;** |  | [optional] 
**Status** | **string** | Available values: Open, Resolved, Closed. | [optional] 
**EffectiveAt** | **DateTimeOffset** |  | [optional] 
**AsAt** | **DateTimeOffset** |  | [optional] 
**Runs** | [**List&lt;ComplianceBreachV3RunResponse&gt;**](ComplianceBreachV3RunResponse.md) |  | [optional] 
**ClosedAt** | **DateTimeOffset?** |  | [optional] 
**CloseReason** | **string** |  | [optional] 
**Description** | **string** |  | [optional] 
**WorkflowTaskDefinitionId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**WorkflowTaskId** | **string** |  | [optional] 
**Properties** | [**Dictionary&lt;string, PerpetualProperty&gt;**](PerpetualProperty.md) |  | [optional] 
**VarVersion** | [**ModelVersion**](ModelVersion.md) |  | [optional] 
**Links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId? id = new ResourceId();

ResourceId? ruleId = new ResourceId();

ResourceId? portfolioId = new ResourceId();

string group = "example group";
string type = "example type";
List<string> breachedLimitLevels = new List<string>();
string status = "example status";
List<ComplianceBreachV3RunResponse> runs = new List<ComplianceBreachV3RunResponse>();
string closeReason = "example closeReason";
string description = "example description";
ResourceId? workflowTaskDefinitionId = new ResourceId();

string workflowTaskId = "example workflowTaskId";
Dictionary<string, PerpetualProperty> properties = new Dictionary<string, PerpetualProperty>();
ModelVersion? varVersion = new ModelVersion();

List<Link> links = new List<Link>();

ComplianceBreachV3Response complianceBreachV3ResponseInstance = new ComplianceBreachV3Response(
    id: id,
    ruleId: ruleId,
    portfolioId: portfolioId,
    group: group,
    type: type,
    breachedLimitLevels: breachedLimitLevels,
    status: status,
    effectiveAt: effectiveAt,
    asAt: asAt,
    runs: runs,
    closedAt: closedAt,
    closeReason: closeReason,
    description: description,
    workflowTaskDefinitionId: workflowTaskDefinitionId,
    workflowTaskId: workflowTaskId,
    properties: properties,
    varVersion: varVersion,
    links: links);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

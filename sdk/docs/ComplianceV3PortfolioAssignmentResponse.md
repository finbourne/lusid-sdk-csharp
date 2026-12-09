# Lusid.Sdk.Model.ComplianceV3PortfolioAssignmentResponse
The V3 compliance rules attached to a portfolio.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PortfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**RuleIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [optional] 
**AsAt** | **DateTimeOffset** |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId? portfolioId = new ResourceId();

List<ResourceId> ruleIds = new List<ResourceId>();

ComplianceV3PortfolioAssignmentResponse complianceV3PortfolioAssignmentResponseInstance = new ComplianceV3PortfolioAssignmentResponse(
    portfolioId: portfolioId,
    ruleIds: ruleIds,
    asAt: asAt);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

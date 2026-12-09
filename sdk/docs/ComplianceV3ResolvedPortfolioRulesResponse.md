# Lusid.Sdk.Model.ComplianceV3ResolvedPortfolioRulesResponse
The V3 compliance rules that apply to a portfolio, each with its definition and how it came to apply.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PortfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**AsAt** | **DateTimeOffset** |  | [optional] 
**Rules** | [**List&lt;ComplianceV3ResolvedPortfolioRule&gt;**](ComplianceV3ResolvedPortfolioRule.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId? portfolioId = new ResourceId();

List<ComplianceV3ResolvedPortfolioRule> rules = new List<ComplianceV3ResolvedPortfolioRule>();

ComplianceV3ResolvedPortfolioRulesResponse complianceV3ResolvedPortfolioRulesResponseInstance = new ComplianceV3ResolvedPortfolioRulesResponse(
    portfolioId: portfolioId,
    asAt: asAt,
    rules: rules);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.ComplianceV3ResolvedPortfolioRule
A V3 compliance rule that applies to a portfolio, and how it came to apply.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Rule** | [**ComplianceRuleV3Response**](ComplianceRuleV3Response.md) |  | [optional] 
**Source** | **string** | Available values: Direct. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ComplianceRuleV3Response? rule = new ComplianceRuleV3Response();

string source = "example source";

ComplianceV3ResolvedPortfolioRule complianceV3ResolvedPortfolioRuleInstance = new ComplianceV3ResolvedPortfolioRule(
    rule: rule,
    source: source);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

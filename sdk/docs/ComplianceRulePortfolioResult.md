# Lusid.Sdk.Model.ComplianceRulePortfolioResult
A rule's result for one portfolio it was assigned to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Portfolio** | [**ComplianceRuleResultPortfolioDetail**](ComplianceRuleResultPortfolioDetail.md) |  | 
**Status** | **string** |  | 
**GroupCounts** | [**ComplianceBreakdownGroupCounts**](ComplianceBreakdownGroupCounts.md) |  | 
**GroupIds** | **List&lt;int&gt;** |  | 

```csharp
using Lusid.Sdk.Model;
using System;

ComplianceRuleResultPortfolioDetail portfolio = new ComplianceRuleResultPortfolioDetail();
string status = "status";
ComplianceBreakdownGroupCounts groupCounts = new ComplianceBreakdownGroupCounts();
List<int> groupIds = new List<int>();

ComplianceRulePortfolioResult complianceRulePortfolioResultInstance = new ComplianceRulePortfolioResult(
    portfolio: portfolio,
    status: status,
    groupCounts: groupCounts,
    groupIds: groupIds);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

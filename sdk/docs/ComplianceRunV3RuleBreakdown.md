# Lusid.Sdk.Model.ComplianceRunV3RuleBreakdown
What one V3 compliance rule did for one portfolio in one run: every group it made with its figures and limits, every  item in each group and what it contributed, and every item it left out and why.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RunId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**PortfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**RuleId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**EffectiveAt** | **DateTimeOffset** |  | [optional] 
**AsAt** | **DateTimeOffset** |  | [optional] 
**Schedule** | **string** | Available values: PreTrade, PostTrade. | [optional] 
**InstigatedAt** | **DateTimeOffset** |  | [optional] 
**CompletedAt** | **DateTimeOffset?** |  | [optional] 
**Subject** | **string** | Available values: Holdings, Orders. | [optional] 
**Outcome** | **string** | Available values: Success, Warning, Failure, MissingData, Errored. | [optional] 
**Description** | **string** |  | [optional] 
**Unit** | **string** | Available values: Absolute, Percentage. | [optional] 
**PortfolioDenominator** | **decimal?** |  | [optional] 
**DenominatorProperty** | **string** |  | [optional] 
**DenominatorDescription** | **string** |  | [optional] 
**MissingData** | **List&lt;string&gt;** |  | [optional] 
**AffectedOrders** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [optional] 
**ReportCurrency** | **string** |  | [optional] 
**Groups** | [**List&lt;ComplianceRunV3BreakdownGroup&gt;**](ComplianceRunV3BreakdownGroup.md) |  | [optional] 
**AdvancedFilterGroups** | [**List&lt;ComplianceRunV3BreakdownAdvancedFilterGroup&gt;**](ComplianceRunV3BreakdownAdvancedFilterGroup.md) |  | [optional] 
**ExcludedItems** | [**List&lt;ComplianceRunV3BreakdownExcludedItem&gt;**](ComplianceRunV3BreakdownExcludedItem.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId? runId = new ResourceId();

ResourceId? portfolioId = new ResourceId();

ResourceId? ruleId = new ResourceId();

string schedule = "example schedule";
string subject = "example subject";
string outcome = "example outcome";
string description = "example description";
string unit = "example unit";
string denominatorProperty = "example denominatorProperty";
string denominatorDescription = "example denominatorDescription";
List<string> missingData = new List<string>();
List<ResourceId> affectedOrders = new List<ResourceId>();
string reportCurrency = "example reportCurrency";
List<ComplianceRunV3BreakdownGroup> groups = new List<ComplianceRunV3BreakdownGroup>();
List<ComplianceRunV3BreakdownAdvancedFilterGroup> advancedFilterGroups = new List<ComplianceRunV3BreakdownAdvancedFilterGroup>();
List<ComplianceRunV3BreakdownExcludedItem> excludedItems = new List<ComplianceRunV3BreakdownExcludedItem>();

ComplianceRunV3RuleBreakdown complianceRunV3RuleBreakdownInstance = new ComplianceRunV3RuleBreakdown(
    runId: runId,
    portfolioId: portfolioId,
    ruleId: ruleId,
    effectiveAt: effectiveAt,
    asAt: asAt,
    schedule: schedule,
    instigatedAt: instigatedAt,
    completedAt: completedAt,
    subject: subject,
    outcome: outcome,
    description: description,
    unit: unit,
    portfolioDenominator: portfolioDenominator,
    denominatorProperty: denominatorProperty,
    denominatorDescription: denominatorDescription,
    missingData: missingData,
    affectedOrders: affectedOrders,
    reportCurrency: reportCurrency,
    groups: groups,
    advancedFilterGroups: advancedFilterGroups,
    excludedItems: excludedItems);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

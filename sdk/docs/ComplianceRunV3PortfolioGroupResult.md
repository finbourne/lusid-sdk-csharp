# Lusid.Sdk.Model.ComplianceRunV3PortfolioGroupResult
One group of a rule that did not succeed within a saved portfolio result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**GroupKey** | **string** |  | [optional] 
**Outcome** | **string** | Available values: Success, Warning, Failure, MissingData, Errored. | [optional] 
**Description** | **string** |  | [optional] 
**OrderIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [optional] 
**MissingData** | [**List&lt;ComplianceRunV3MissingDataItem&gt;**](ComplianceRunV3MissingDataItem.md) |  | [optional] 
**MissingDataCount** | **int** |  | [optional] 
**BreachedLimitLevels** | **List&lt;string&gt;** |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string groupKey = "example groupKey";
string outcome = "example outcome";
string description = "example description";
List<ResourceId> orderIds = new List<ResourceId>();
List<ComplianceRunV3MissingDataItem> missingData = new List<ComplianceRunV3MissingDataItem>();
List<string> breachedLimitLevels = new List<string>();

ComplianceRunV3PortfolioGroupResult complianceRunV3PortfolioGroupResultInstance = new ComplianceRunV3PortfolioGroupResult(
    groupKey: groupKey,
    outcome: outcome,
    description: description,
    orderIds: orderIds,
    missingData: missingData,
    missingDataCount: missingDataCount,
    breachedLimitLevels: breachedLimitLevels);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

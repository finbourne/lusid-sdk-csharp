# Lusid.Sdk.Model.ComplianceBreakdownGroupCounts
The number of a rule's breakdown groups measured on a portfolio, by status.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Passed** | **int** |  | 
**Warning** | **int** |  | 
**Failed** | **int** |  | 
**MissingData** | **int** |  | 

```csharp
using Lusid.Sdk.Model;
using System;


ComplianceBreakdownGroupCounts complianceBreakdownGroupCountsInstance = new ComplianceBreakdownGroupCounts(
    passed: passed,
    warning: warning,
    failed: failed,
    missingData: missingData);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

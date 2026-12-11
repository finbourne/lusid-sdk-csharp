# Lusid.Sdk.Model.RecAdoptedResultCounts
Counts for the results of earlier instances that a result set currently adopts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Total** | **int** | The number of results this result set currently adopts. | 
**ByReviewStatus** | [**RecResultCountByReviewStatus**](RecResultCountByReviewStatus.md) |  | 
**OpenExceptions** | [**RecOpenExceptionCounts**](RecOpenExceptionCounts.md) |  | 
**ClosedExceptions** | [**RecClosedExceptionCounts**](RecClosedExceptionCounts.md) |  | 

```csharp
using Lusid.Sdk.Model;
using System;

RecResultCountByReviewStatus byReviewStatus = new RecResultCountByReviewStatus();
RecOpenExceptionCounts openExceptions = new RecOpenExceptionCounts();
RecClosedExceptionCounts closedExceptions = new RecClosedExceptionCounts();

RecAdoptedResultCounts recAdoptedResultCountsInstance = new RecAdoptedResultCounts(
    total: total,
    byReviewStatus: byReviewStatus,
    openExceptions: openExceptions,
    closedExceptions: closedExceptions);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

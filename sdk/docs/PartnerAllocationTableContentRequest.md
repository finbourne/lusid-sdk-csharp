# Lusid.Sdk.Model.PartnerAllocationTableContentRequest
The request to replace the content of a partner allocation table: its declarations of completeness and its rows.  The table keeps its fund and its period.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Complete** | **bool** | Whether the rows are the whole of the period&#39;s allocation in every bucket, so nothing is left to share. Defaults to false. | [optional] 
**CompleteBuckets** | **List&lt;string&gt;** | The buckets the rows are the whole of the period&#39;s allocation in, where the table is not complete as a whole. | [optional] 
**Rows** | [**List&lt;PartnerAllocationTableRow&gt;**](PartnerAllocationTableRow.md) | The amounts supplied, in the order they were supplied. | 

```csharp
using Lusid.Sdk.Model;
using System;

bool complete = //"True";
List<string> completeBuckets = new List<string>();
List<PartnerAllocationTableRow> rows = new List<PartnerAllocationTableRow>();

PartnerAllocationTableContentRequest partnerAllocationTableContentRequestInstance = new PartnerAllocationTableContentRequest(
    complete: complete,
    completeBuckets: completeBuckets,
    rows: rows);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

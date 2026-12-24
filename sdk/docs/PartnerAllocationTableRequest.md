# Lusid.Sdk.Model.PartnerAllocationTableRequest
The request to supply a partner allocation table for a partnership fund: the amounts of one period's profit and  loss that each investor record takes exactly, bucket by bucket.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | **string** | The code of the table. Together with the scope of the fund this uniquely identifies the table. | 
**PeriodStart** | **DateTimeOffset** | The start of the period the amounts belong to, exclusive. A date: midnight UTC. | 
**PeriodEnd** | **DateTimeOffset** | The end of the period the amounts belong to, inclusive. A date: midnight UTC. A fund has one table for a period. | 
**Complete** | **bool** | Whether the rows are the whole of the period&#39;s allocation in every bucket, so nothing is left to share. Defaults to false. | [optional] 
**CompleteBuckets** | **List&lt;string&gt;** | The buckets the rows are the whole of the period&#39;s allocation in, where the table is not complete as a whole. | [optional] 
**Rows** | [**List&lt;PartnerAllocationTableRow&gt;**](PartnerAllocationTableRow.md) | The amounts supplied, in the order they were supplied. | 

```csharp
using Lusid.Sdk.Model;
using System;

string code = "code";
bool complete = //"True";
List<string> completeBuckets = new List<string>();
List<PartnerAllocationTableRow> rows = new List<PartnerAllocationTableRow>();

PartnerAllocationTableRequest partnerAllocationTableRequestInstance = new PartnerAllocationTableRequest(
    code: code,
    periodStart: periodStart,
    periodEnd: periodEnd,
    complete: complete,
    completeBuckets: completeBuckets,
    rows: rows);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

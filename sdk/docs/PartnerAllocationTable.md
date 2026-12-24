# Lusid.Sdk.Model.PartnerAllocationTable
A partner allocation table as it is stored: the amounts of one period's profit and loss an accountant supplied for  a partnership fund, with where the table is in its life and how many contents it has held.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | [**ResourceId**](ResourceId.md) |  | 
**FundId** | [**ResourceId**](ResourceId.md) |  | 
**PeriodStart** | **DateTimeOffset** | The start of the period the amounts belong to, exclusive. A date: midnight UTC. | 
**PeriodEnd** | **DateTimeOffset** | The end of the period the amounts belong to, inclusive. A date: midnight UTC. A fund has one table for a period. | 
**Complete** | **bool** | Whether the rows are the whole of the period&#39;s allocation in every bucket, so nothing is left to share. Defaults to false. | 
**CompleteBuckets** | **List&lt;string&gt;** | The buckets the rows are the whole of the period&#39;s allocation in, where the table is not complete as a whole. | 
**Rows** | [**List&lt;PartnerAllocationTableRow&gt;**](PartnerAllocationTableRow.md) | The amounts supplied, in the order they were supplied. | 
**Status** | **string** | Where the table is in its life. Available values: Draft, Computed, Booked, Reversed. A table is a Draft when it is created and when its content is replaced, and Computed once a dry run of it has passed. | 
**VarVersion** | **int** | Counts the contents the table has held: 1 when it is created, and one more each time its content is replaced. A change of status alone leaves it as it is. | 
**AsAt** | **DateTimeOffset** | The asAt datetime at which the table reads this way. | 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId id = new ResourceId();
ResourceId fundId = new ResourceId();
bool complete = //"True";
List<string> completeBuckets = new List<string>();
List<PartnerAllocationTableRow> rows = new List<PartnerAllocationTableRow>();
string status = "status";

PartnerAllocationTable partnerAllocationTableInstance = new PartnerAllocationTable(
    id: id,
    fundId: fundId,
    periodStart: periodStart,
    periodEnd: periodEnd,
    complete: complete,
    completeBuckets: completeBuckets,
    rows: rows,
    status: status,
    varVersion: varVersion,
    asAt: asAt);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

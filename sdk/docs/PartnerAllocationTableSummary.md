# Lusid.Sdk.Model.PartnerAllocationTableSummary
A partner allocation table as a list of a fund's tables gives it: everything of the stored table but its rows,  with how many rows it has. The rows are read by getting the table.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | [**ResourceId**](ResourceId.md) |  | 
**FundId** | [**ResourceId**](ResourceId.md) |  | 
**PeriodStart** | **DateTimeOffset** | The start of the period the amounts belong to, exclusive. A date: midnight UTC. | 
**PeriodEnd** | **DateTimeOffset** | The end of the period the amounts belong to, inclusive. A date: midnight UTC. A fund has one table for a period. | 
**Complete** | **bool** | Whether the rows are the whole of the period&#39;s allocation in every bucket, so nothing is left to share. Defaults to false. | 
**CompleteBuckets** | **List&lt;string&gt;** | The buckets the rows are the whole of the period&#39;s allocation in, where the table is not complete as a whole. | 
**RowCount** | **int** | How many rows the table has. Get the table to read them. | 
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
string status = "status";

PartnerAllocationTableSummary partnerAllocationTableSummaryInstance = new PartnerAllocationTableSummary(
    id: id,
    fundId: fundId,
    periodStart: periodStart,
    periodEnd: periodEnd,
    complete: complete,
    completeBuckets: completeBuckets,
    rowCount: rowCount,
    status: status,
    varVersion: varVersion,
    asAt: asAt);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

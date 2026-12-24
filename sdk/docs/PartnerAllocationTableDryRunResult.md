# Lusid.Sdk.Model.PartnerAllocationTableDryRunResult
The dry run of a partner allocation table: the table as the dry run left it, the period's allocation with the  table's rows applied, and what became of each bucket the table holds. Nothing is booked.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Table** | [**PartnerAllocationTable**](PartnerAllocationTable.md) |  | 
**Run** | [**PartnerAllocationRunResult**](PartnerAllocationRunResult.md) |  | 
**Buckets** | [**List&lt;PartnerAllocationTableBucketOutcome&gt;**](PartnerAllocationTableBucketOutcome.md) | What became of each bucket the table holds. | 

```csharp
using Lusid.Sdk.Model;
using System;

PartnerAllocationTable table = new PartnerAllocationTable();
PartnerAllocationRunResult run = new PartnerAllocationRunResult();
List<PartnerAllocationTableBucketOutcome> buckets = new List<PartnerAllocationTableBucketOutcome>();

PartnerAllocationTableDryRunResult partnerAllocationTableDryRunResultInstance = new PartnerAllocationTableDryRunResult(
    table: table,
    run: run,
    buckets: buckets);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

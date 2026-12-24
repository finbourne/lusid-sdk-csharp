# Lusid.Sdk.Model.PartnerAllocationTableBucketOutcome
What became of one bucket a partner allocation table holds in a dry run.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Bucket** | **string** | The allocation bucket. | 
**PoolAmount** | **decimal** | The period&#39;s amount in the bucket, signed as the partners&#39; capital moves. | 
**Supplied** | **decimal** | The sum of the table&#39;s rows in the bucket. | 
**Remainder** | **decimal** | The pool amount less the supplied sum, of either sign. Zero for a complete bucket. | 
**Complete** | **bool** | Whether the table declares the bucket complete. | 
**RemainderSharedBy** | **List&lt;string&gt;** | The investor records who shared the remainder. Empty when there was none. | 

```csharp
using Lusid.Sdk.Model;
using System;

string bucket = "bucket";decimal poolAmount = "poolAmount";
decimal supplied = "supplied";
decimal remainder = "remainder";

bool complete = //"True";
List<string> remainderSharedBy = new List<string>();

PartnerAllocationTableBucketOutcome partnerAllocationTableBucketOutcomeInstance = new PartnerAllocationTableBucketOutcome(
    bucket: bucket,
    poolAmount: poolAmount,
    supplied: supplied,
    remainder: remainder,
    complete: complete,
    remainderSharedBy: remainderSharedBy);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

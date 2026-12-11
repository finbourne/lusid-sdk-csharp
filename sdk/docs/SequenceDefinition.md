# Lusid.Sdk.Model.SequenceDefinition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | [**ResourceId**](ResourceId.md) |  | 
**Increment** | **long** | The Resource Id of the sequence definition | 
**MinValue** | **long** | The minimum value of the sequence | 
**MaxValue** | **long** | The maximum value of the sequence | 
**Start** | **long** | The start value of the sequence | 
**Value** | **long?** | The last used value of the sequence | [optional] 
**Cycle** | **bool** | Indicates if the sequence would start from minimun value once it reaches maximum value. If set to false, a failure would return if the sequence reaches maximum value. | 
**Pattern** | **string** | The pattern to be used to generate next values in the sequence. | [optional] 
**Purpose** | **string** | What the values of the sequence are intended to be used for. Null if the sequence has no purpose. Available values: TransactionId, SettlementInstructionId, OrderId, BlockId, PlacementId, ExecutionId, AllocationId, PaymentInstructionId, PaymentRecordId. | [optional] 
**Links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId id = new ResourceId();
bool cycle = //"True";
string pattern = "example pattern";
string purpose = "example purpose";
List<Link> links = new List<Link>();

SequenceDefinition sequenceDefinitionInstance = new SequenceDefinition(
    id: id,
    increment: increment,
    minValue: minValue,
    maxValue: maxValue,
    start: start,
    value: value,
    cycle: cycle,
    pattern: pattern,
    purpose: purpose,
    links: links);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

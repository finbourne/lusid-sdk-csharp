# Lusid.Sdk.Model.SetSequencePurposeRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Purpose** | **string** | What the values of the sequence are intended to be used for. Replaces any purpose the sequence already has. Leave out or set to null to clear the purpose. Available values: TransactionId, SettlementInstructionId, OrderId, BlockId, PlacementId, ExecutionId, AllocationId, PaymentInstructionId, PaymentRecordId. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string purpose = "example purpose";

SetSequencePurposeRequest setSequencePurposeRequestInstance = new SetSequencePurposeRequest(
    purpose: purpose);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

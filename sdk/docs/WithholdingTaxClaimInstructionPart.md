# Lusid.Sdk.Model.WithholdingTaxClaimInstructionPart

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DividendTransactionId** | **string** | The id of the dividend transaction whose reclaim leg the part is. | 
**SubHoldingKeys** | [**Dictionary&lt;string, PerpetualProperty&gt;**](PerpetualProperty.md) | The sub-holding key values of the part. | [optional] 
**AppliedAmount** | **decimal** | The amount of the instruction that LUSID applied to the part, in the claim currency. | 
**HeldAmount** | **decimal** | The part of the applied amount that the part of the claim holds beyond its amount, in the claim currency. | 

```csharp
using Lusid.Sdk.Model;
using System;

string dividendTransactionId = "dividendTransactionId";
Dictionary<string, PerpetualProperty> subHoldingKeys = new Dictionary<string, PerpetualProperty>();decimal appliedAmount = "appliedAmount";
decimal heldAmount = "heldAmount";


WithholdingTaxClaimInstructionPart withholdingTaxClaimInstructionPartInstance = new WithholdingTaxClaimInstructionPart(
    dividendTransactionId: dividendTransactionId,
    subHoldingKeys: subHoldingKeys,
    appliedAmount: appliedAmount,
    heldAmount: heldAmount);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

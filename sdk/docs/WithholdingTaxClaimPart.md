# Lusid.Sdk.Model.WithholdingTaxClaimPart

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DividendTransactionId** | **string** | The id of the dividend transaction that booked the part. | 
**SubHoldingKeys** | [**Dictionary&lt;string, PerpetualProperty&gt;**](PerpetualProperty.md) | The sub-holding keys of the part. | [optional] 
**ClaimAmount** | **decimal** | The amount of tax to reclaim on the part, in the claim currency. | 
**BaseAmountAtCreation** | **decimal?** | The amount of the part in the base currency, at the exchange rate of the dividend&#39;s trade date. Null when the dividend recorded no rate. | [optional] 
**BaseOutstandingAtCreation** | **decimal?** | The amount that the part still owes in the base currency, at the exchange rate of the dividend&#39;s trade date. Null when the dividend recorded no rate. | [optional] 
**Status** | **string** | The status of the part. Available values: Open, PartiallyReceived, FullyReceived, WrittenOff. | 
**Received** | **decimal** | The amount received in cash on the part, in the claim currency. | 
**WrittenOff** | **decimal** | The amount written off on the part, in the claim currency. | 
**Outstanding** | **decimal** | The amount that the part still owes, in the claim currency. | 
**InstructionIds** | **List&lt;string&gt;** | The ids of the settlement instructions that settled or wrote off the part, in settlement date order. | 
**CorrectedUpBy** | **decimal?** | The amount by which a correction raised the part after a write-off or a receipt that states the claim amount at booking, in the claim currency. The booking with the latest settlement date decides, so a later booking that records the corrected claim clears it. A later booking on the whole claim clears it too. Null when no such booking shows a rise that the part still owes. A booking that covers several parts of the claim shows on the claim, not on a part. | [optional] 
**Held** | **decimal** | The cash that the part holds beyond its amount, in the claim currency, with the sign of the claim amount. Zero when it holds none. | [optional] 
**OverreceivedBy** | **decimal?** | The part of the held cash that a correction caused, in the claim currency, with the sign of the claim amount: the amount by which the part is now below the claim amount at booking that a receipt states, up to the held cash. It has no value when no correction caused held cash. A booking that covers several parts of the claim shows on the claim, not on a part. | [optional] 
**Windfall** | **decimal** | The held cash of the part that confirmations took as windfall, in the claim currency, with the sign of the claim amount. Zero when none is confirmed. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string dividendTransactionId = "dividendTransactionId";
Dictionary<string, PerpetualProperty> subHoldingKeys = new Dictionary<string, PerpetualProperty>();decimal claimAmount = "claimAmount";

string status = "status";decimal received = "received";
decimal writtenOff = "writtenOff";
decimal outstanding = "outstanding";

List<string> instructionIds = new List<string>();decimal? held = "example held";decimal? windfall = "example windfall";

WithholdingTaxClaimPart withholdingTaxClaimPartInstance = new WithholdingTaxClaimPart(
    dividendTransactionId: dividendTransactionId,
    subHoldingKeys: subHoldingKeys,
    claimAmount: claimAmount,
    baseAmountAtCreation: baseAmountAtCreation,
    baseOutstandingAtCreation: baseOutstandingAtCreation,
    status: status,
    received: received,
    writtenOff: writtenOff,
    outstanding: outstanding,
    instructionIds: instructionIds,
    correctedUpBy: correctedUpBy,
    held: held,
    overreceivedBy: overreceivedBy,
    windfall: windfall);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

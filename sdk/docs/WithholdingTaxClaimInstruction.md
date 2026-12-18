# Lusid.Sdk.Model.WithholdingTaxClaimInstruction

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstructionId** | **string** | The id of the settlement instruction. | 
**Kind** | **string** | What the instruction is: Receipt for cash, WriteOff for a write-off, or HeldConfirmation for a confirmation of held cash as windfall. Available values: Receipt, WriteOff, HeldConfirmation. | 
**Amount** | **decimal?** | The amount that the instruction states, in the claim currency. For a receipt in another currency that states no amount in the claim currency: the amount that LUSID applied to this claim, or null when LUSID did not apply it. | [optional] 
**Date** | **DateTimeOffset** | The actual settlement datetime of the instruction. | 
**Status** | **string** | What LUSID did with the instruction: Applied, Rejected when LUSID refused it on the claim, Invalid when LUSID could not put it on the claim, or Inactive when it was cancelled. Available values: Applied, Rejected, Invalid, Inactive. | 
**ProblemCode** | **string** | Why LUSID did not apply the instruction. Null when the instruction is Applied or Inactive. | [optional] 
**ReasonCode** | **string** | The reason code of a write-off or of a confirmation of held cash. Null for a receipt. | [optional] 
**PaidCurrency** | **string** | The currency of the cash paid, for a receipt in another currency than the claim currency. Null otherwise. | [optional] 
**PaidAmount** | **decimal?** | The cash paid, in the paid currency, for a receipt in another currency than the claim currency. Null otherwise. | [optional] 
**CustodianAccountId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**AppliedAmount** | **decimal?** | The amount of the instruction that LUSID applied to the claim, in the claim currency, with the sign of the claim amount. A receipt applies in full: what the claim cannot take of it is held, and is also in the held amount. A write-off applies no more than the claim owed, and a confirmation of held cash no more than the claim held. An instruction that names more than one claim shows on each claim the amount that LUSID applied to that claim. Zero when the instruction is not Applied. Null when LUSID has no record of the amount, or shared a receipt between a claim owed to the portfolio and a claim that it owes. | [optional] 
**HeldAmount** | **decimal?** | The part of the applied amount that the claim holds beyond its amount, in the claim currency: the part of a receipt for more than the claim owed. The applied amount less the held amount is what a receipt settled of the claim. A confirmation of held cash takes cash that is already in the held amount of a receipt, and does not lower it. Zero when the claim holds none of it. Null when LUSID has no record of the amount, or shared a receipt between a claim owed to the portfolio and a claim that it owes. | [optional] 
**Parts** | [**List&lt;WithholdingTaxClaimInstructionPart&gt;**](WithholdingTaxClaimInstructionPart.md) | The applied and the held amount of the instruction on each part of the claim. A part on which the instruction has neither amount has no entry. Empty when the applied amount and the held amount are zero or null. | 

```csharp
using Lusid.Sdk.Model;
using System;

string instructionId = "instructionId";
string kind = "kind";
string status = "status";
string problemCode = "example problemCode";
string reasonCode = "example reasonCode";
string paidCurrency = "example paidCurrency";
ResourceId? custodianAccountId = new ResourceId();

List<WithholdingTaxClaimInstructionPart> parts = new List<WithholdingTaxClaimInstructionPart>();

WithholdingTaxClaimInstruction withholdingTaxClaimInstructionInstance = new WithholdingTaxClaimInstruction(
    instructionId: instructionId,
    kind: kind,
    amount: amount,
    date: date,
    status: status,
    problemCode: problemCode,
    reasonCode: reasonCode,
    paidCurrency: paidCurrency,
    paidAmount: paidAmount,
    custodianAccountId: custodianAccountId,
    appliedAmount: appliedAmount,
    heldAmount: heldAmount,
    parts: parts);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

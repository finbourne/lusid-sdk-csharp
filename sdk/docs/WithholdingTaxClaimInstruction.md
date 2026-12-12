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

```csharp
using Lusid.Sdk.Model;
using System;

string instructionId = "instructionId";
string kind = "kind";
string status = "status";
string problemCode = "example problemCode";
string reasonCode = "example reasonCode";
string paidCurrency = "example paidCurrency";

WithholdingTaxClaimInstruction withholdingTaxClaimInstructionInstance = new WithholdingTaxClaimInstruction(
    instructionId: instructionId,
    kind: kind,
    amount: amount,
    date: date,
    status: status,
    problemCode: problemCode,
    reasonCode: reasonCode,
    paidCurrency: paidCurrency,
    paidAmount: paidAmount);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

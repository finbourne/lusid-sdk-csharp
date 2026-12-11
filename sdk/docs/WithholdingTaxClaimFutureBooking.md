# Lusid.Sdk.Model.WithholdingTaxClaimFutureBooking

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstructionId** | **string** | The id of the settlement instruction that is the booking. | 
**Kind** | **string** | What the booking is: Receipt for cash, WriteOff for a write-off, or HeldConfirmation for a confirmation of held cash as windfall. Available values: Receipt, WriteOff, HeldConfirmation. | 
**Amount** | **decimal?** | The booked amount in the claim currency, with the sign of the instruction. Null when a receipt in another currency states no amount in the claim currency. | [optional] 
**Date** | **DateTimeOffset** | The actual settlement datetime of the booking. | 

```csharp
using Lusid.Sdk.Model;
using System;

string instructionId = "instructionId";
string kind = "kind";

WithholdingTaxClaimFutureBooking withholdingTaxClaimFutureBookingInstance = new WithholdingTaxClaimFutureBooking(
    instructionId: instructionId,
    kind: kind,
    amount: amount,
    date: date);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

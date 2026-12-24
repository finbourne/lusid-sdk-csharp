# Lusid.Sdk.Model.WithholdingTaxClaimInstructionCorrection

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstructionId** | **string** | The id of the settlement instruction. | 
**Kind** | **string** | What the instruction is after the write: Receipt for cash, WriteOff for a write-off, or HeldConfirmation for a confirmation of held cash as windfall. For a deletion: what it was before. Available values: Receipt, WriteOff, HeldConfirmation. | 
**Type** | **string** | What the write changed: AmountChanged, DateChanged, Cancelled, Reactivated when a cancelled instruction was made active again, Deleted when the instruction was deleted or a write put it on another transaction or another claim, Rebooked when it was booked on the claim again after that, KindChanged when it became a receipt, a write-off or a confirmation of held cash, or BookedAfterYearEnd when the write booked the instruction after the last year-end of the portfolio&#39;s fund reported the claim, for a date up to that year-end. A BookedAfterYearEnd correction is listed only when the year-end is asked for. Available values: AmountChanged, DateChanged, Cancelled, Reactivated, Deleted, Rebooked, KindChanged, BookedAfterYearEnd. | 
**ModifiedAsAt** | **DateTimeOffset** | The asAt datetime at which the write was entered. | 
**AmountBefore** | **decimal?** | For AmountChanged and Deleted: the amount that the instruction stated before the write, in the claim currency. Null when it stated none, and for any other type. | [optional] 
**AmountAfter** | **decimal?** | For AmountChanged, Rebooked and BookedAfterYearEnd: the amount that the instruction states after the write, in the claim currency. Null when it states none, and for any other type. | [optional] 
**DateBefore** | **DateTimeOffset?** | For DateChanged and Deleted: the actual settlement datetime of the instruction before the write. Null for any other type. | [optional] 
**DateAfter** | **DateTimeOffset?** | For DateChanged, Rebooked and BookedAfterYearEnd: the actual settlement datetime of the instruction after the write. Null for any other type. | [optional] 
**KindBefore** | **string** | For KindChanged: what the instruction was before the write. Kind then gives what it is after. Null for any other type. Available values: Receipt, WriteOff, HeldConfirmation. | [optional] 
**SinceYearEnd** | **bool?** | True when the write changed the closed year after the last year-end of the portfolio&#39;s fund reported it: the write was entered after that year-end reported the instruction, and the instruction is active and dated up to the year-end before or after the write. False when it did not. The year-end is the fund&#39;s last accepted valuation point with clear-down that ends on or before the effective datetime. Null when the request does not set includeYearEnd, when the year-end could not be read, or when the portfolio has no fund year-end: for example the portfolio is not in exactly one fund, the caller may not read the fund, or the fund has no such valuation point. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string instructionId = "instructionId";
string kind = "kind";
string type = "type";
string kindBefore = "example kindBefore";
bool? sinceYearEnd = //"True";

WithholdingTaxClaimInstructionCorrection withholdingTaxClaimInstructionCorrectionInstance = new WithholdingTaxClaimInstructionCorrection(
    instructionId: instructionId,
    kind: kind,
    type: type,
    modifiedAsAt: modifiedAsAt,
    amountBefore: amountBefore,
    amountAfter: amountAfter,
    dateBefore: dateBefore,
    dateAfter: dateAfter,
    kindBefore: kindBefore,
    sinceYearEnd: sinceYearEnd);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

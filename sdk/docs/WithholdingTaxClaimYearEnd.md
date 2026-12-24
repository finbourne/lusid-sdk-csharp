# Lusid.Sdk.Model.WithholdingTaxClaimYearEnd

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EffectiveAt** | **DateTimeOffset** | The effective datetime at which the year-end ends. | 
**AsAt** | **DateTimeOffset** | The asAt datetime at which the year-end read its transactions. A booking that was entered after it is not in the amounts of the year-end, unless the fund added it to the year-end as a post-close activity. | 
**ClaimAmount** | **decimal?** | The amount of tax to reclaim that the year-end reported for the dividends of the claim, in the claim currency. The amounts of the year-end are found by the dividends of the claim, so they do not depend on the claim id. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] 
**Status** | **string** | The status of the claim at the year-end, from the amounts that the year-end reported. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. Available values: Open, PartiallyReceived, FullyReceived, WrittenOff. | [optional] 
**Received** | **decimal?** | The amount received in cash on the claim at the year-end, in the claim currency. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] 
**WrittenOff** | **decimal?** | The amount written off on the claim at the year-end, in the claim currency. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] 
**Outstanding** | **decimal?** | The amount that the claim still owed at the year-end, in the claim currency. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] 
**Held** | **decimal?** | The cash that the claim held beyond its amount at the year-end, in the claim currency, with the sign of the claim amount. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] 
**Windfall** | **decimal?** | The held cash of the claim that confirmations had taken as windfall at the year-end, in the claim currency, with the sign of the claim amount. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] 
**CorrectedSince** | **bool** | Whether the claim was corrected since the year-end: true when the claim at the year-end datetime, read at the asAt of the list, differs from what the year-end reported in claim amount, received, written off, held or windfall. A dividend that the year-end reported in the claim and that is in no claim now also counts. A booking that is dated after the year-end is in neither, so it is not a correction. | 

```csharp
using Lusid.Sdk.Model;
using System;

string status = "example status";
bool correctedSince = //"True";

WithholdingTaxClaimYearEnd withholdingTaxClaimYearEndInstance = new WithholdingTaxClaimYearEnd(
    effectiveAt: effectiveAt,
    asAt: asAt,
    claimAmount: claimAmount,
    status: status,
    received: received,
    writtenOff: writtenOff,
    outstanding: outstanding,
    held: held,
    windfall: windfall,
    correctedSince: correctedSince);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

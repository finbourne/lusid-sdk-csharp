# Lusid.Sdk.Model.UpsertWithholdingTaxClaimDeadlineRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Fund** | [**ResourceId**](ResourceId.md) |  | [optional] 
**TaxMarket** | **string** | The tax market the deadline applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. | 
**EffectiveAt** | **string** | The effective datetime or cut label of the deadline. The deadline applies to a claim whose pay date is on or after the UTC date of this datetime. With the fund and the tax market it identifies the deadline: a later effectiveAt for the same fund and tax market supersedes it from that date. | 
**DeadlineMonths** | **int** | A withholding tax reclaim claim expires this whole number of months after its pay date, or after the end of the calendar year of its pay date, as the deadline basis says. It is from 0 to 1200. | 
**DeadlineBasis** | **string** | The date the months count from: PayDate, the pay date of the claim, or EndOfPayDateYear, the end of the calendar year of the pay date. Available values: PayDate, EndOfPayDateYear. | 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId? fund = new ResourceId();

string taxMarket = "taxMarket";
string effectiveAt = "effectiveAt";
string deadlineBasis = "deadlineBasis";

UpsertWithholdingTaxClaimDeadlineRequest upsertWithholdingTaxClaimDeadlineRequestInstance = new UpsertWithholdingTaxClaimDeadlineRequest(
    fund: fund,
    taxMarket: taxMarket,
    effectiveAt: effectiveAt,
    deadlineMonths: deadlineMonths,
    deadlineBasis: deadlineBasis);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

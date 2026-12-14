# Lusid.Sdk.Model.AllocationEventDealReset
What an Equalisation event moved of one commitment line's paid-in in one deal, or at fund level, so that after the close the line holds its paid-in share there.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InvestorRecordId** | **string** | The investor record that holds the line. | [optional] 
**CommitmentLineId** | **string** | The commitment line whose paid-in moved. | [optional] 
**OriginMemberShortCode** | **string** | The deal the paid-in moved in. Absent means fund level: paid-in that no call named a deal for. | [optional] 
**Amount** | **decimal** | What the line gained in the deal or at fund level, in the event currency; negative where it gave up. | [optional] 
**UnroundedShare** | **decimal** | What the line holds in the deal or at fund level after the close, before rounding to the currency&#39;s minor unit. Later events that weight on paid-in for a deal use this figure. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string investorRecordId = "example investorRecordId";
string commitmentLineId = "example commitmentLineId";
string originMemberShortCode = "example originMemberShortCode";decimal? amount = "example amount";decimal? unroundedShare = "example unroundedShare";

AllocationEventDealReset allocationEventDealResetInstance = new AllocationEventDealReset(
    investorRecordId: investorRecordId,
    commitmentLineId: commitmentLineId,
    originMemberShortCode: originMemberShortCode,
    amount: amount,
    unroundedShare: unroundedShare);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

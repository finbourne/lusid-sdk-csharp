# Lusid.Sdk.Model.AllocationEventBasisWarning
One thing the basis source had to work around when it read the register for an Allocation Event.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | **string** | The warning, for example MissingFeeRate or RoundingPartnerNotParticipant. | [optional] 
**InvestorRecordId** | **string** | The investor record the warning concerns, or absent when it concerns the event as a whole. | [optional] 
**CommitmentLineId** | **string** | The commitment (register) line the warning concerns, for example the line a DealPaidInLineWeighsNothing warning found with nothing paid into the deal. Absent when the warning concerns the investor record or the event as a whole. | [optional] 
**OriginMemberShortCode** | **string** | The deal the warning concerns, as the short code of the structure member it originates from, for example the deal a DealPaidInLineWeighsNothing warning&#39;s line has paid nothing into. Absent when the warning concerns no one deal. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string code = "example code";
string investorRecordId = "example investorRecordId";
string commitmentLineId = "example commitmentLineId";
string originMemberShortCode = "example originMemberShortCode";

AllocationEventBasisWarning allocationEventBasisWarningInstance = new AllocationEventBasisWarning(
    code: code,
    investorRecordId: investorRecordId,
    commitmentLineId: commitmentLineId,
    originMemberShortCode: originMemberShortCode);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.AllocationEventDefaulter
One line that defaulted on the call a Default names: what the request asked for and what moved to the defaulted state.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CommitmentLineId** | **string** | The commitment line that defaulted. It must have been called on the defaulted call, have something outstanding on it, and not be defaulted on it already. | [optional] 
**Amount** | **decimal?** | The amount the line defaulted on, in the call currency: above zero and at most what the line still owes on the call. Absent means its whole outstanding. | [optional] 
**InvestorRecordId** | **string** | The investor record that holds the line, as the call shared it. | [optional] 
**DefaultedAmount** | **decimal?** | What moved to the defaulted state on the call&#39;s receivables: still owed by the investor, but no longer counted as capital the fund expects. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string commitmentLineId = "example commitmentLineId";
string investorRecordId = "example investorRecordId";

AllocationEventDefaulter allocationEventDefaulterInstance = new AllocationEventDefaulter(
    commitmentLineId: commitmentLineId,
    amount: amount,
    investorRecordId: investorRecordId,
    defaultedAmount: defaultedAmount);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

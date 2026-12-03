# Lusid.Sdk.Model.AllocationEventRefundPayment
One payment of a refund owed to an investor record on a booked capital call, as recorded.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InvestorRecordId** | **string** | The investor record the refund is paid to. | [optional] 
**Amount** | **decimal** | The amount paid, in the event currency. Must be positive, no finer than the currency&#39;s minor unit, and no more than the refund still payable to the investor record on the event. | [optional] 
**PaidDate** | **DateTimeOffset** | The date the cash was paid out. Not before the receipt that created the refund payable, and not in a closed period (a Final or Candidate valuation point ending on or after it). | [optional] 
**Reference** | **string** | The caller&#39;s reference for the payment, for instance a payment instruction id. Posting the same reference again returns the event unchanged and writes nothing. | [optional] 
**PostingId** | **string** | The identifier of the fund-side posting the payment was written under. | [optional] 
**Stands** | **bool** | Whether the payment still stands. False once it has been reversed: the refund is then owed again. | [optional] 
**CommitmentLineId** | **string** | The commitment line whose refund the payment paid. | [optional] 
**ReversedOn** | **DateTimeOffset?** | The date the payment&#39;s reversal was posted at, when it has been reversed. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string investorRecordId = "example investorRecordId";decimal? amount = "example amount";
string reference = "example reference";
string postingId = "example postingId";
bool stands = //"True";
string commitmentLineId = "example commitmentLineId";

AllocationEventRefundPayment allocationEventRefundPaymentInstance = new AllocationEventRefundPayment(
    investorRecordId: investorRecordId,
    amount: amount,
    paidDate: paidDate,
    reference: reference,
    postingId: postingId,
    stands: stands,
    commitmentLineId: commitmentLineId,
    reversedOn: reversedOn);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

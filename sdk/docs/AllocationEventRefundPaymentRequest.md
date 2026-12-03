# Lusid.Sdk.Model.AllocationEventRefundPaymentRequest
The request used to pay out a refund owed to an investor whose receipt against a booked capital call exceeded  what it owed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InvestorRecordId** | **string** | The investor record the refund is paid to. | 
**Amount** | **decimal** | The amount paid, in the event currency. Must be positive, no finer than the currency&#39;s minor unit, and no more than the refund still payable to the investor record on the event. | 
**PaidDate** | **DateTimeOffset** | The date the cash was paid out. Not before the receipt that created the refund payable, and not in a closed period (a Final or Candidate valuation point ending on or after it). | 
**Reference** | **string** | The caller&#39;s reference for the payment, for instance a payment instruction id. Posting the same reference again returns the event unchanged and writes nothing. | 
**CommitmentLineId** | **string** | The commitment line whose refund is paid. Optional when only one of the investor record&#39;s lines has a refund owed on the event; required when several do. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string investorRecordId = "investorRecordId";decimal amount = "amount";

string reference = "reference";
string commitmentLineId = "example commitmentLineId";

AllocationEventRefundPaymentRequest allocationEventRefundPaymentRequestInstance = new AllocationEventRefundPaymentRequest(
    investorRecordId: investorRecordId,
    amount: amount,
    paidDate: paidDate,
    reference: reference,
    commitmentLineId: commitmentLineId);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.AllocationEventReverseRequest
The request used to reverse a booked Allocation Event: why, and when the mirror postings are dated.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Reason** | **string** | Why the booked event is being reversed. | 
**EffectiveAt** | **DateTimeOffset?** | The date to post the mirror entries at. Defaults to the original event date unless that period is closed, when it defaults to the current date. | [optional] 
**Backdated** | **bool** | Whether to post the mirror entries at the original event date even when that period is closed. Defaults to false. | [optional] 
**ReceiptReference** | **string** | The reference, or posting id, of a cure receipt on the event to reverse instead of the event: the defaulter&#39;s receipt against its defaulted receivable. Its cash becomes a refund payable to the defaulter and the Default&#39;s defaulted receivable and overcall are restored. Refused while a refund payment the cure gave rise to stands. | [optional] 
**RefundPaymentReference** | **string** | The reference of a refund payment on the event to reverse instead of the event: the refund becomes payable again and its cash comes back into the books. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string reason = "reason";
bool backdated = //"True";
string receiptReference = "example receiptReference";
string refundPaymentReference = "example refundPaymentReference";

AllocationEventReverseRequest allocationEventReverseRequestInstance = new AllocationEventReverseRequest(
    reason: reason,
    effectiveAt: effectiveAt,
    backdated: backdated,
    receiptReference: receiptReference,
    refundPaymentReference: refundPaymentReference);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

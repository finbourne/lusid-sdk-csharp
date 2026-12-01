# Lusid.Sdk.Model.ManagementFeeRequest
The request to calculate a period's management fee for the partners of a partnership fund.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PeriodStart** | **DateTimeOffset** | The start of the fee period, exclusive. | 
**PeriodEnd** | **DateTimeOffset** | The end of the fee period, inclusive. | 
**Basis** | **string** | The capital base the fee is charged on. Available values: Auto, CommittedCapital, InvestedCapital. Auto charges on committed capital until the investment period ends and on invested capital after. | [optional] 
**Offsets** | [**List&lt;ManagementFeeOffset&gt;**](ManagementFeeOffset.md) | Fee income received by the manager that offsets the management fee. A run with an offset is refused when the partners bearing a fee in the period are charged in more than one currency. | [optional] 
**Book** | **bool** | When true, the net fee per partner is booked. | [optional] 
**Prepaid** | **bool** | When true with book, the period&#39;s fee is booked in advance: the fund prepays each partner&#39;s gross fee per component against the fee payable at the period&#39;s start, and the partnership ledger is not charged. Offsets are not prepaid. Fee runs accruing inside the period then charge the fee against the prepayment, up to its balance and at the prepayment&#39;s rate, and any excess against the payable; an offset arising inside the period reduces the payable, and any part of it above the payable is booked as a receivable from the manager. Defaults to false. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string basis = "example basis";
List<ManagementFeeOffset> offsets = new List<ManagementFeeOffset>();
bool book = //"True";
bool prepaid = //"True";

ManagementFeeRequest managementFeeRequestInstance = new ManagementFeeRequest(
    periodStart: periodStart,
    periodEnd: periodEnd,
    basis: basis,
    offsets: offsets,
    book: book,
    prepaid: prepaid);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

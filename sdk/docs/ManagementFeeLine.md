# Lusid.Sdk.Model.ManagementFeeLine
One partner's management fee for the period.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InvestorRecordId** | **string** | The investor record the fee belongs to. | 
**BasisAmount** | **decimal** | The capital the fee was charged on. | 
**Rate** | **decimal** | The annual fee rate applied. | 
**DayCountFraction** | **decimal** | The fraction of a year the period covers, on an ACT/365 basis. | 
**Gross** | **decimal** | The fee before offsets, rounded to the minor unit of the currency the fee is charged in. | 
**Offset** | **decimal** | The offset applied to the fee. | 
**Net** | **decimal** | The fee after offsets. | 
**CarriedForward** | **decimal** | Offset in excess of the fee, carried forward to the next period. | 
**Waived** | **bool** | Whether the partner is fee-exempt and the fee was waived. | 
**Currency** | **string** | The currency the fee is charged in and rounded to: the partner&#39;s commitment currency, or the fund&#39;s base currency when the partner names none. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string investorRecordId = "investorRecordId";decimal basisAmount = "basisAmount";
decimal rate = "rate";
decimal dayCountFraction = "dayCountFraction";
decimal gross = "gross";
decimal offset = "offset";
decimal net = "net";
decimal carriedForward = "carriedForward";

bool waived = //"True";
string currency = "example currency";

ManagementFeeLine managementFeeLineInstance = new ManagementFeeLine(
    investorRecordId: investorRecordId,
    basisAmount: basisAmount,
    rate: rate,
    dayCountFraction: dayCountFraction,
    gross: gross,
    offset: offset,
    net: net,
    carriedForward: carriedForward,
    waived: waived,
    currency: currency);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

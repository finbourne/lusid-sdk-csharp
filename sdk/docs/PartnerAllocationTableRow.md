# Lusid.Sdk.Model.PartnerAllocationTableRow
One row of a partner allocation table: the amount of the period's profit and loss in one allocation bucket that  an investor record takes exactly.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InvestorRecordId** | **string** | The investor record the amount is for. | 
**Bucket** | **string** | The allocation bucket of the fund&#39;s allocation bucket set the amount is in. | 
**Amount** | **decimal** | The amount the investor record takes exactly, in the fund&#39;s currency, signed as the partner&#39;s capital moves. | 
**LineId** | **string** | The register line the amount is for, where the row names one. | [optional] 
**Currency** | **string** | The currency of the amount, where the row states one. The amount is in the fund&#39;s currency, so a dry run refuses a row that states another. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string investorRecordId = "investorRecordId";
string bucket = "bucket";decimal amount = "amount";

string lineId = "example lineId";
string currency = "example currency";

PartnerAllocationTableRow partnerAllocationTableRowInstance = new PartnerAllocationTableRow(
    investorRecordId: investorRecordId,
    bucket: bucket,
    amount: amount,
    lineId: lineId,
    currency: currency);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

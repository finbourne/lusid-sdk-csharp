# Lusid.Sdk.Model.DeleteWithholdingTaxClaimDeadlineRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Fund** | [**ResourceId**](ResourceId.md) |  | [optional] 
**TaxMarket** | **string** | The tax market the deadline applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. | 
**EffectiveAt** | **string** | The effective datetime or cut label of the deadline. The deadline applies to a claim whose pay date is on or after the UTC date of this datetime. With the fund and the tax market it identifies the deadline: a later effectiveAt for the same fund and tax market supersedes it from that date. | 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId? fund = new ResourceId();

string taxMarket = "taxMarket";
string effectiveAt = "effectiveAt";

DeleteWithholdingTaxClaimDeadlineRequest deleteWithholdingTaxClaimDeadlineRequestInstance = new DeleteWithholdingTaxClaimDeadlineRequest(
    fund: fund,
    taxMarket: taxMarket,
    effectiveAt: effectiveAt);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

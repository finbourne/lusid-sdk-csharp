# Lusid.Sdk.Model.AmortisationComponents
An amount of amortisation and the components it falls under: premium, original issue discount, market discount and  acquisition premium. The components add up to the total.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Total** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**Premium** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**OriginalIssueDiscount** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**MarketDiscount** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**AcquisitionPremium** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

CurrencyAndAmount? total = new CurrencyAndAmount();

CurrencyAndAmount? premium = new CurrencyAndAmount();

CurrencyAndAmount? originalIssueDiscount = new CurrencyAndAmount();

CurrencyAndAmount? marketDiscount = new CurrencyAndAmount();

CurrencyAndAmount? acquisitionPremium = new CurrencyAndAmount();


AmortisationComponents amortisationComponentsInstance = new AmortisationComponents(
    total: total,
    premium: premium,
    originalIssueDiscount: originalIssueDiscount,
    marketDiscount: marketDiscount,
    acquisitionPremium: acquisitionPremium);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

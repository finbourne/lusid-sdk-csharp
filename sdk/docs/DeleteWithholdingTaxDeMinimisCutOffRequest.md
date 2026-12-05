# Lusid.Sdk.Model.DeleteWithholdingTaxDeMinimisCutOffRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Portfolio** | [**ResourceId**](ResourceId.md) |  | [optional] 
**TaxMarket** | **string** | The tax market the cut-off applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every tax market. | [optional] 
**InstrumentType** | **string** | The instrument type the cut-off applies to: your own class of the instrument that paid the income, the same value as in your withholding tax rate datasets. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every instrument type. | [optional] 
**EffectiveAt** | **string** | The effective datetime or cut label from which the cut-off applies. With the portfolio, the tax market, the instrument type and the base currency it identifies the cut-off: a later effectiveAt for the same portfolio, tax market, instrument type and base currency supersedes it from then on. | 
**BaseCurrency** | **string** | The base currency of the portfolios the cut-off applies to, which is the currency of the cut-off amount. The cut-off applies only to a portfolio with this base currency, and its amount is never converted. It is compared exactly and case-sensitively. | 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId? portfolio = new ResourceId();

string taxMarket = "example taxMarket";
string instrumentType = "example instrumentType";
string effectiveAt = "effectiveAt";
string baseCurrency = "baseCurrency";

DeleteWithholdingTaxDeMinimisCutOffRequest deleteWithholdingTaxDeMinimisCutOffRequestInstance = new DeleteWithholdingTaxDeMinimisCutOffRequest(
    portfolio: portfolio,
    taxMarket: taxMarket,
    instrumentType: instrumentType,
    effectiveAt: effectiveAt,
    baseCurrency: baseCurrency);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

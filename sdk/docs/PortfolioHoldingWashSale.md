# Lusid.Sdk.Model.PortfolioHoldingWashSale
What a holding of a portfolio elected into the UsWashSales loss deferral regime carries for tax beside its  book figures: the disallowed losses sitting in its shares, its tax cost, and the date the holding period of  those shares runs from. The holding's own cost and purchase date are not changed. All amounts are in the  portfolio currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Adjustment** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**TaxCost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**AdjustedUnits** | **decimal** |  | [optional] 
**AdjustedHoldingStartDate** | **DateTimeOffset?** |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

CurrencyAndAmount? adjustment = new CurrencyAndAmount();

CurrencyAndAmount? taxCost = new CurrencyAndAmount();
decimal? adjustedUnits = "example adjustedUnits";

PortfolioHoldingWashSale portfolioHoldingWashSaleInstance = new PortfolioHoldingWashSale(
    adjustment: adjustment,
    taxCost: taxCost,
    adjustedUnits: adjustedUnits,
    adjustedHoldingStartDate: adjustedHoldingStartDate);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.RealisedGainLossWashSalePart
The shares of a realised-gain/loss leg that carried one wash sale adjustment and one holding period. A leg has  one part unless the tax lot it closed held shares that replaced an earlier loss beside shares that did not.  All amounts are in the portfolio currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Units** | **decimal** |  | [optional] 
**Proceeds** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**BookCost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**AdjustmentReleased** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**ReleasedWashSaleId** | **string** |  | [optional] 
**TaxCost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**DisallowedLoss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**AllowedLoss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**TaxGainLoss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**AdjustedHoldingStartDate** | **DateTimeOffset** |  | [optional] 
**Term** | **string** | Available values: Short, Long. | [optional] 
**Status** | **string** | Available values: Final, Provisional. | [optional] 
**Replacements** | [**List&lt;RealisedGainLossWashSaleReplacement&gt;**](RealisedGainLossWashSaleReplacement.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;
decimal? units = "example units";
CurrencyAndAmount? proceeds = new CurrencyAndAmount();

CurrencyAndAmount? bookCost = new CurrencyAndAmount();

CurrencyAndAmount? adjustmentReleased = new CurrencyAndAmount();

string releasedWashSaleId = "example releasedWashSaleId";
CurrencyAndAmount? taxCost = new CurrencyAndAmount();

CurrencyAndAmount? disallowedLoss = new CurrencyAndAmount();

CurrencyAndAmount? allowedLoss = new CurrencyAndAmount();

CurrencyAndAmount? taxGainLoss = new CurrencyAndAmount();

string term = "example term";
string status = "example status";
List<RealisedGainLossWashSaleReplacement> replacements = new List<RealisedGainLossWashSaleReplacement>();

RealisedGainLossWashSalePart realisedGainLossWashSalePartInstance = new RealisedGainLossWashSalePart(
    units: units,
    proceeds: proceeds,
    bookCost: bookCost,
    adjustmentReleased: adjustmentReleased,
    releasedWashSaleId: releasedWashSaleId,
    taxCost: taxCost,
    disallowedLoss: disallowedLoss,
    allowedLoss: allowedLoss,
    taxGainLoss: taxGainLoss,
    adjustedHoldingStartDate: adjustedHoldingStartDate,
    term: term,
    status: status,
    replacements: replacements);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

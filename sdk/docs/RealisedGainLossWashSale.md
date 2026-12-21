# Lusid.Sdk.Model.RealisedGainLossWashSale
The US wash sale figures the engine worked for a realised-gain/loss leg of a portfolio elected into the  UsWashSales loss deferral regime: the loss disallowed and the loss that stands, the tax cost and the tax gain  or loss, whether the figures can still change, and the parts of the leg with their holding period and the  shares that replaced them. The leg's own cost and realised figures are the book figures and are not changed.  All amounts are in the portfolio currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DisallowedLoss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**AllowedLoss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**AdjustmentReleased** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**TaxCost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**TaxGainLoss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**Status** | **string** | Available values: Final, Provisional. | [optional] 
**Parts** | [**List&lt;RealisedGainLossWashSalePart&gt;**](RealisedGainLossWashSalePart.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

CurrencyAndAmount? disallowedLoss = new CurrencyAndAmount();

CurrencyAndAmount? allowedLoss = new CurrencyAndAmount();

CurrencyAndAmount? adjustmentReleased = new CurrencyAndAmount();

CurrencyAndAmount? taxCost = new CurrencyAndAmount();

CurrencyAndAmount? taxGainLoss = new CurrencyAndAmount();

string status = "example status";
List<RealisedGainLossWashSalePart> parts = new List<RealisedGainLossWashSalePart>();

RealisedGainLossWashSale realisedGainLossWashSaleInstance = new RealisedGainLossWashSale(
    disallowedLoss: disallowedLoss,
    allowedLoss: allowedLoss,
    adjustmentReleased: adjustmentReleased,
    taxCost: taxCost,
    taxGainLoss: taxGainLoss,
    status: status,
    parts: parts);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

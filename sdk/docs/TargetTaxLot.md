# Lusid.Sdk.Model.TargetTaxLot
Used to specify holdings target amounts at the tax-lot level

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Units** | **decimal** | The number of units of the instrument in this tax-lot. | 
**Cost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**PortfolioCost** | **decimal?** | The total cost of the tax-lot in the transaction portfolio&#39;s base currency. | [optional] 
**Price** | **decimal?** | The purchase price of each unit of the instrument held in this tax-lot. This forms part of the unique key required for multiple tax-lots. | [optional] 
**PurchaseDate** | **DateTimeOffset?** | The purchase date of this tax-lot. This forms part of the unique key required for multiple tax-lots. | [optional] 
**SettlementDate** | **DateTimeOffset?** | The settlement date of the tax-lot&#39;s opening transaction. | [optional] 
**NotionalCost** | **decimal?** | The notional cost of the tax-lot&#39;s opening transaction. | [optional] 
**VariationMargin** | **decimal?** | The variation margin of the tax-lot&#39;s opening transaction. | [optional] 
**VariationMarginPortfolioCcy** | **decimal?** | The variation margin in portfolio currency of the tax-lot&#39;s opening transaction. | [optional] 
**AmortisedCost** | **decimal?** | The amortised cost of the tax-lot in the settlement currency, for example a supplied amortised cost at migration. If supplied, this value seeds the tax-lot&#39;s amortised cost at the adjustment date and amortisation continues forward from it; if not supplied, the amortised cost defaults to the cost of the tax-lot. | [optional] 
**CurrentFace** | **decimal?** | The current face of the tax-lot, i.e. its outstanding notional after any reduction by the instrument&#39;s pool factor. If supplied, this value seeds the tax-lot&#39;s current face, so that later paydowns on an asset-backed instrument reduce the cost against it; if not supplied, a tax-lot that already has a current face keeps its pool factor as its units change. | [optional] 
**ChargeableGainsTakeOn** | [**ChargeableGainsTakeOn**](ChargeableGainsTakeOn.md) |  | [optional] 
**VariationMarginAccrued** | **decimal?** | The accrued interest already settled through variation margin on the tax-lot, in the settlement currency. | [optional] 
**VariationMarginAccruedPortfolioCcy** | **decimal?** | The accrued interest already settled through variation margin on the tax-lot, in the portfolio currency. | [optional] 
**Balance** | **decimal?** | The balance of the tax-lot in the settlement currency. Only used for a position in a FlexibleDeposit or a standalone FlexibleLoan, where the balance of the tax-lot is set, or adjusted, to this value. If populated for any other instrument, the value is ignored. | [optional] 
**AccruedInterest** | **decimal?** | The accrued interest of the tax-lot at the start of the effective date, in the settlement currency. Only used for a position in a FlexibleDeposit or a standalone FlexibleLoan, where the accrued interest of the tax-lot is set, or adjusted, to this value. If populated for any other instrument, the value is ignored. | [optional] 
**SuppliedEffectiveYield** | **decimal?** | The effective yield of the tax-lot, as an annual rate compounded on the bond&#39;s coupon frequency, for example 0.05 for 5%. If supplied, the tax-lot&#39;s cost is amortised at this yield from the adjustment date forward, in place of the yield LUSID solves, and any balance the yield leaves is recognised on the date the amortisation runs to; if not supplied, a tax-lot that already has a supplied effective yield keeps it. A yield supplied before a call or put date the tax-lot is amortised to ends with that date, after which the cost is amortised at the yield LUSID solves unless a yield is supplied on or after that date; a yield supplied on or after that date, whether or not its value has changed, is used from the day after it is supplied towards the next call, put or maturity. A valuation on the date of an adjustment that carries a yield reports no amortisation diagnostics for the tax-lot, because the tax-lot is stated on that date; this shows on a call or put date where the yield is restated, on the date a corrected yield arrives and on a take-on date. | [optional] 
**WashSaleTakeOn** | [**WashSaleTakeOn**](WashSaleTakeOn.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;
decimal units = "units";

CurrencyAndAmount? cost = new CurrencyAndAmount();

ChargeableGainsTakeOn? chargeableGainsTakeOn = new ChargeableGainsTakeOn();

WashSaleTakeOn? washSaleTakeOn = new WashSaleTakeOn();


TargetTaxLot targetTaxLotInstance = new TargetTaxLot(
    units: units,
    cost: cost,
    portfolioCost: portfolioCost,
    price: price,
    purchaseDate: purchaseDate,
    settlementDate: settlementDate,
    notionalCost: notionalCost,
    variationMargin: variationMargin,
    variationMarginPortfolioCcy: variationMarginPortfolioCcy,
    amortisedCost: amortisedCost,
    currentFace: currentFace,
    chargeableGainsTakeOn: chargeableGainsTakeOn,
    variationMarginAccrued: variationMarginAccrued,
    variationMarginAccruedPortfolioCcy: variationMarginAccruedPortfolioCcy,
    balance: balance,
    accruedInterest: accruedInterest,
    suppliedEffectiveYield: suppliedEffectiveYield,
    washSaleTakeOn: washSaleTakeOn);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

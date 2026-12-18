# Lusid.Sdk.Model.MarketQuote
The market quote for an observable which will be used to calibrate the market data,  including the format of the quote.  e.g. a volatility quote for a specific strike and expiry  the par rate of a swap                This is a slimmed down version of a full Quote that can be stored in our QuoteStore to  remove lineage, price source etc. for ease of use when creating complex market data.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**QuoteType** | **string** | Available values: Price, Spread, Rate, LogNormalVol, NormalVol, ParSpread, IsdaSpread, Upfront, Index, Ratio, Delta, PoolFactor, InflationAssumption, DirtyPrice, PrincipalWriteOff, InterestDeferred, InterestShortfall, ConstituentWeightFactor, ForwardPrice, DiscountFactor, PrincipalDistributed, EffectiveYield, WeightedAverageCoupon, WeightedAverageMaturity, ConstantPrepaymentRate, InterestPaid. | 
**Value** | **decimal** | Numeric value of the quote | 

```csharp
using Lusid.Sdk.Model;
using System;

string quoteType = "quoteType";decimal value = "value";


MarketQuote marketQuoteInstance = new MarketQuote(
    quoteType: quoteType,
    value: value);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

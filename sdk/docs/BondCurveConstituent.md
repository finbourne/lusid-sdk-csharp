# Lusid.Sdk.Model.BondCurveConstituent
One bond of a BondCurveData: which bond it is, its price, and optionally the band inside which a miss by  the fitted curve costs nothing.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstrumentIdentifiers** | **Dictionary&lt;string, string&gt;** | The identifiers of a mastered bond, written as on a transaction: a map from an identifier key such as  &#39;Instrument/default/Isin&#39; to its value. Several identifiers can be given. The definition of the bond is  read from the instrument master when the curve is built, at the effective date and as-at time of the  valuation, and the identifiers are resolved as they are for a transaction, in the instrument scopes of  the curve. Identifiers that match no instrument, or more than one, fail the curve.  At most 10 identifiers, each key and each value at most 256 characters long.  Give exactly one of &#x60;instrumentIdentifiers&#x60; and &#x60;instrument&#x60;. | [optional] 
**Instrument** | [**LusidInstrument**](LusidInstrument.md) |  | [optional] 
**Quote** | [**MarketQuote**](MarketQuote.md) |  | [optional] 
**BidOfferSpread** | **decimal?** | The full width of the band from bid to offer, in the units of the quote, centred on the quote.  A quote of 97.10 with a spread of 0.50 gives a band of 96.85 to 97.35.  Cannot be given together with &#x60;bid&#x60; or &#x60;ask&#x60;. When no band is given, the fit tolerance of the curve applies. | [optional] 
**Bid** | [**MarketQuote**](MarketQuote.md) |  | [optional] 
**Ask** | [**MarketQuote**](MarketQuote.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

Dictionary<string, string> instrumentIdentifiers = new Dictionary<string, string>();
LusidInstrument? instrument = new LusidInstrument();

MarketQuote? quote = new MarketQuote();

MarketQuote? bid = new MarketQuote();

MarketQuote? ask = new MarketQuote();


BondCurveConstituent bondCurveConstituentInstance = new BondCurveConstituent(
    instrumentIdentifiers: instrumentIdentifiers,
    instrument: instrument,
    quote: quote,
    bidOfferSpread: bidOfferSpread,
    bid: bid,
    ask: ask);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

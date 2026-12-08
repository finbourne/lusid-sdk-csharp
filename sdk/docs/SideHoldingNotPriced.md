# Lusid.Sdk.Model.SideHoldingNotPriced
A holding that the bid or offer side of a valuation point could not price, and why.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Side** | **string** | The side that could not be priced for the holding: Bid or Offer. | 
**Instrument** | **string** | The holding&#39;s instrument, as its LUSID instrument id. | 
**Units** | **decimal** | The units held. | 
**RuleStack** | **string** | The recipe&#39;s market rules the side&#39;s price was looked for in: bidMarketRules or offerMarketRules. | 
**Reason** | **string** | Why the side could not be priced for the holding, naming the market data that was missing. | 

```csharp
using Lusid.Sdk.Model;
using System;

string side = "side";
string instrument = "instrument";decimal units = "units";

string ruleStack = "ruleStack";
string reason = "reason";

SideHoldingNotPriced sideHoldingNotPricedInstance = new SideHoldingNotPriced(
    side: side,
    instrument: instrument,
    units: units,
    ruleStack: ruleStack,
    reason: reason);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

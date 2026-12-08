# Lusid.Sdk.Model.SideHoldingReadAtMid
Market data a holding depends on that the bid or offer side of a valuation point read at its mid value, and why.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Side** | **string** | The side that read the mid value: Bid or Offer. | 
**Instrument** | **string** | The holding&#39;s instrument, as its LUSID instrument id. | 
**Units** | **decimal** | The units held. | 
**MarketData** | **string** | The market data the side read at its mid value. | 
**Reason** | **string** | Why the side read it at mid. UseMidPolicy: an instrument price the side&#39;s market rules did not find, taken from mid because the recipe&#39;s missing price policy for the side is UseMid. StackRuleOnMid: an instrument price found by a rule in the side&#39;s market rules that itself reads the mid field; stackRule says which. SpreadDerived: an instrument price derived from the mid price and a half spread (mid to one side) that a rule of quote type Spread in the side&#39;s market rules found; spread says how much. | 
**MarketValue** | **decimal?** | The holding&#39;s market value on that side, in the fund&#39;s currency. Absent when the side did not value the holding. | [optional] 
**StackRule** | **int?** | The position, counted from one, of the rule in the side&#39;s market rules that read the mid field. Absent unless the reason is StackRuleOnMid. | [optional] 
**Spread** | **decimal?** | The half spread (mid to one side) the side&#39;s price was derived with, as a fraction of the mid price: 0.005 is 0.5%, taken off the mid price on the bid side and added to it on the offer side. Absent unless the reason is SpreadDerived. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string side = "side";
string instrument = "instrument";decimal units = "units";

string marketData = "marketData";
string reason = "reason";

SideHoldingReadAtMid sideHoldingReadAtMidInstance = new SideHoldingReadAtMid(
    side: side,
    instrument: instrument,
    units: units,
    marketData: marketData,
    reason: reason,
    marketValue: marketValue,
    stackRule: stackRule,
    spread: spread);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

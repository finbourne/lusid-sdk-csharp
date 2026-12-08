# Lusid.Sdk.Model.SideMarketDataReadAtMid
A curve, volatility surface or yield or rate quote that the bid or offer side of a valuation point read at its mid  value, listed once for the side.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Side** | **string** | The side that read the mid value: Bid or Offer. | 
**MarketData** | **string** | The curve, volatility surface or yield or rate quote the side read at its mid value. | 
**Reason** | **string** | Why the side read it at mid. CurveOrSurfaceNotInStack: a curve or volatility surface that no rule in the side&#39;s market rules matches. YieldOrRateQuoteNotInStack: a yield or rate quote that no rule in the side&#39;s market rules matches. | 
**Holdings** | **int** | How many of the fund&#39;s holdings depend on it on that side. | 

```csharp
using Lusid.Sdk.Model;
using System;

string side = "side";
string marketData = "marketData";
string reason = "reason";

SideMarketDataReadAtMid sideMarketDataReadAtMidInstance = new SideMarketDataReadAtMid(
    side: side,
    marketData: marketData,
    reason: reason,
    holdings: holdings);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

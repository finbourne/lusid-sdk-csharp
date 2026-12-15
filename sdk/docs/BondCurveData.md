# Lusid.Sdk.Model.BondCurveData
A curve defined by a list of bonds, each with its price stated on the curve. LUSID fits one smooth curve to  them: by default a spline on the instantaneous forward rate with a penalty on its curvature.  A bond is named by its identifiers, and its definition is then read from the instrument master when the  curve is built, or it is given as a full definition. Prices, and bids and asks where they are known, are  always stated on the curve and never read from the quote store.  The fitted curve can be used wherever a discount or projection curve is used. It is always fitted to the  quote of each bond, whatever the pricing basis of the valuation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MarketDataType** | **string** | Available values: DiscountFactorCurveData, EquityVolSurfaceData, FxVolSurfaceData, IrVolCubeData, OpaqueMarketData, YieldCurveData, FxForwardCurveData, FxForwardPipsCurveData, FxForwardTenorCurveData, FxForwardTenorPipsCurveData, FxForwardCurveByQuoteReference, CreditSpreadCurveData, EquityCurveByPricesData, ConstantVolatilitySurface, InflationCurveData, SpreadCurveData, BondCurveData. | 
**BaseDate** | **DateTimeOffset** | The date the curve is for. Discount factors read from the curve are from this date. | 
**SettlementDate** | **DateTimeOffset?** | The date the prices settle on. Optional: the base date when omitted. It must not be before the base date.  It is where the fitted curve starts: its discount factor is 1 there, each quote is turned into a dirty price  on it (a clean price has the accrued interest of this date added), and each bond&#39;s cash flows after it are  discounted to it. The days from the base date to the settlement date are covered by carrying the fitted  curve back over them, so a value on the base date is the value on the settlement date carried back. | [optional] 
**DomCcy** | **string** | The currency of the bonds and of the curve. | 
**InstrumentScopes** | **List&lt;string&gt;** | The instrument scopes in which a bond named by identifiers is looked up, as on a portfolio. The scopes  are searched in order and the default scope is searched last. When omitted or empty, only the default  scope is searched. | [optional] 
**Constituents** | [**List&lt;BondCurveConstituent&gt;**](BondCurveConstituent.md) | The bonds the curve is fitted to. If any of them cannot be resolved or priced, the curve fails as a whole:  no bond is left out to let the rest of the curve build. | 
**Lineage** | **string** | Description of the complex market data&#39;s lineage e.g. &#39;FundAccountant_GreenQuality&#39;. | [optional] 
**MarketDataOptions** | [**MarketDataOptions**](MarketDataOptions.md) |  | [optional] 
**VarVersion** | [**ModelVersion**](ModelVersion.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string domCcy = "domCcy";
List<string> instrumentScopes = new List<string>();
List<BondCurveConstituent> constituents = new List<BondCurveConstituent>();
string lineage = "example lineage";
MarketDataOptions? marketDataOptions = new MarketDataOptions();

ModelVersion? varVersion = new ModelVersion();


BondCurveData bondCurveDataInstance = new BondCurveData(
    baseDate: baseDate,
    settlementDate: settlementDate,
    domCcy: domCcy,
    instrumentScopes: instrumentScopes,
    constituents: constituents,
    lineage: lineage,
    marketDataOptions: marketDataOptions,
    varVersion: varVersion);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

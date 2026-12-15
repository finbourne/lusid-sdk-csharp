# Lusid.Sdk.Model.ConstantVolatilitySurface
Market Data required to build a volatility surface for pricing.  Single constant volatility point.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MarketDataType** | **string** | Available values: DiscountFactorCurveData, EquityVolSurfaceData, FxVolSurfaceData, IrVolCubeData, OpaqueMarketData, YieldCurveData, FxForwardCurveData, FxForwardPipsCurveData, FxForwardTenorCurveData, FxForwardTenorPipsCurveData, FxForwardCurveByQuoteReference, CreditSpreadCurveData, EquityCurveByPricesData, ConstantVolatilitySurface, InflationCurveData, SpreadCurveData, BondCurveData. | 
**BaseDate** | **DateTimeOffset** | Base date of the engine - this is the reference date for resolution of tenors. | 
**AssetType** | **string** | What is the asset that the engine is for.  Supported string (enumeration) values are: [Cash, Commodity, Credit, Equity, Fx, Rates, FxVol, IrVol, EquityVol, HolidayCalendar, IndexConvention, FlowConvention, CdsFlowConvention, CorporateActions, FxForwards, Quote, Inflation, EquityCurve, All, VendorOpaque]. | 
**Lineage** | **string** |  | [optional] 
**Volatility** | **decimal** | Volatility value. | 
**VarVersion** | [**ModelVersion**](ModelVersion.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string assetType = "assetType";
string lineage = "example lineage";decimal volatility = "volatility";

ModelVersion? varVersion = new ModelVersion();


ConstantVolatilitySurface constantVolatilitySurfaceInstance = new ConstantVolatilitySurface(
    baseDate: baseDate,
    assetType: assetType,
    lineage: lineage,
    volatility: volatility,
    varVersion: varVersion);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

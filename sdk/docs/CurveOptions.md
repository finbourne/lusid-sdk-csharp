# Lusid.Sdk.Model.CurveOptions
Options for configuring how ComplexMarketData representing a 'curve' is interpreted.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MarketDataOptionsType** | **string** | Available values: CurveOptions, VolCubeOptions, BondCurveOptions. Available values: CurveOptions, VolCubeOptions, BondCurveOptions. | 
**DayCountConvention** | **string** | Day count convention of the curve. Default value: Act360. Available values: Actual360, Act360, MoneyMarket, Actual365, Act365, Thirty360, ThirtyU360, Bond, ThirtyE360, EuroBond, ActualActual, ActAct, ActActIsda, ActActIcma, ActActIsma, OneOne, Act364, Act365F, Act365L, Act365_25, Act252, Bus252, NL360, NL365, ActActAFB, Act365Cad, ThirtyActIsda, Thirty365Isda, ThirtyEActIsda, ThirtyE360Isda, ThirtyE365Isda, ThirtyU360EOM, Invalid. | [optional] 
**FrontExtrapolationType** | **string** | What type of extrapolation is used to build the curve  Imagine that the curve is facing the observer(you), then the \&quot;front\&quot; direction is the closest point on the curve onward.    example: 0D tenor to past  Default value: Flat. Available values: None, Flat, Linear, SmithWilson. | [optional] 
**BackExtrapolationType** | **string** | What type of extrapolation is used to build the curve.    Imagine that the curve is facing the observer(you), then the \&quot;back\&quot; direction is the furthest point on the curve onward.  example: 30Y tenor to infinity    Default value: Flat. Available values: None, Flat, Linear, SmithWilson. | [optional] 
**InterpolationType** | **string** | What type of interpolation is used to build the curve. Default value: LinearOnRates. Available values: LinearOnRates, LinearOnLogOfRates, LinearOnDiscountFactors, LinearOnLogDiscountFactors, PiecewiseLinearForward, MonotoneConvex, LinearOnLogProbability. | [optional] 
**OriginAnchor** | **string** | How the curve builder anchors the origin of a bootstrapped curve, i.e. the value the curve  carries in front of its shortest calibration instrument. Default value: ZeroRate, the  historical anchor, under which existing curves are unchanged. Available values: ZeroRate, FirstInstrumentRate. | [optional] 
**SmithWilson** | [**SmithWilsonOptions**](SmithWilsonOptions.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string dayCountConvention = "example dayCountConvention";
string frontExtrapolationType = "example frontExtrapolationType";
string backExtrapolationType = "example backExtrapolationType";
string interpolationType = "example interpolationType";
string originAnchor = "example originAnchor";
SmithWilsonOptions? smithWilson = new SmithWilsonOptions();


CurveOptions curveOptionsInstance = new CurveOptions(
    dayCountConvention: dayCountConvention,
    frontExtrapolationType: frontExtrapolationType,
    backExtrapolationType: backExtrapolationType,
    interpolationType: interpolationType,
    originAnchor: originAnchor,
    smithWilson: smithWilson);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

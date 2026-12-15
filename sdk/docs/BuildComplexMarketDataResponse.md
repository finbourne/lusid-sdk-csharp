# Lusid.Sdk.Model.BuildComplexMarketDataResponse
A curve as built, read at its own nodes and at any further points asked for, with diagnostics on how well  the build reproduces its inputs. The values are those a valuation uses.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CurveType** | **string** | The type of the built curve. | [optional] 
**CurveFamily** | **string** | The family the curve belongs to, which decides the values returned at each point.  Rates: DiscountFactor, ZeroRate, ForwardRate.  Inflation: IndexLevel, ZeroCouponInflationRate, AnnualForwardInflationRate.  FxForward: ForwardFxRate, ForwardPoints.  Credit: SurvivalProbability, HazardRate.  Equity: ForwardPrice.                Available values are: [Rates, Inflation, FxForward, Credit, Equity]. | [optional] 
**BaseDate** | **DateTimeOffset** | The base date of the curve. Tenors are measured from it. | [optional] 
**Interpolation** | **string** | The interpolation in force between the curve&#39;s nodes. | [optional] 
**FrontExtrapolation** | **string** | The extrapolation in force before the curve&#39;s first node. | [optional] 
**BackExtrapolation** | **string** | The extrapolation in force after the curve&#39;s last node. | [optional] 
**Points** | [**List&lt;BuiltCurvePoint&gt;**](BuiltCurvePoint.md) | The curve&#39;s own nodes in date order, followed by the points asked for in the order they were asked for. | [optional] 
**InputDiagnostics** | [**List&lt;BuiltCurveInputDiagnostic&gt;**](BuiltCurveInputDiagnostic.md) | For a curve built from instruments: for each input instrument, the quote given and the value the built  curve gives it. Empty for a curve stored as values. | [optional] 
**DiagnosticsNote** | **string** | Says why there are no input diagnostics, when there are none. | [optional] 
**FitDiagnostics** | [**BuiltCurveFitDiagnostics**](BuiltCurveFitDiagnostics.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string curveType = "example curveType";
string curveFamily = "example curveFamily";
string interpolation = "example interpolation";
string frontExtrapolation = "example frontExtrapolation";
string backExtrapolation = "example backExtrapolation";
List<BuiltCurvePoint> points = new List<BuiltCurvePoint>();
List<BuiltCurveInputDiagnostic> inputDiagnostics = new List<BuiltCurveInputDiagnostic>();
string diagnosticsNote = "example diagnosticsNote";
BuiltCurveFitDiagnostics? fitDiagnostics = new BuiltCurveFitDiagnostics();


BuildComplexMarketDataResponse buildComplexMarketDataResponseInstance = new BuildComplexMarketDataResponse(
    curveType: curveType,
    curveFamily: curveFamily,
    baseDate: baseDate,
    interpolation: interpolation,
    frontExtrapolation: frontExtrapolation,
    backExtrapolation: backExtrapolation,
    points: points,
    inputDiagnostics: inputDiagnostics,
    diagnosticsNote: diagnosticsNote,
    fitDiagnostics: fitDiagnostics);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

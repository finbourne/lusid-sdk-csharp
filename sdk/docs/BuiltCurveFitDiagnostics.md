# Lusid.Sdk.Model.BuiltCurveFitDiagnostics
How well a curve fitted to bonds fits them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Method** | **string** | The form of the fitted curve: PenalisedSpline or NelsonSiegelSvensson. | [optional] 
**SmoothingLevel** | **decimal** | The smoothing level the curve was fitted at. Zero for NelsonSiegelSvensson, which has none. | [optional] 
**RmsYieldError** | **decimal** | The root-mean-square of the yield residuals of the bonds in the fit, as a decimal: 0.0001 is one basis point.  A bond flagged as an outlier is not counted; its own residual is reported with the bond. | [optional] 
**MaxYieldError** | **decimal** | The largest yield residual of any bond in the fit, ignoring its sign, as a decimal.  A bond flagged as an outlier is not counted; its own residual is reported with the bond. | [optional] 
**Iterations** | **int** | The number of solver iterations the fit took. | [optional] 
**Roughness** | **decimal** | The roughness of the fitted forward rates: the integral of the square of their second derivative. | [optional] 
**OutlierCapReached** | **bool** | True when the curve was fitted with excludeOutliers and the flagging of outliers stopped at its cap of one  bond in five while another bond was still beyond the outlier threshold. That bond is in the fit. | [optional] 
**ConvergenceSpeed** | **decimal?** | The Smith-Wilson convergence speed used, when the curve is extrapolated by Smith-Wilson. | [optional] 
**Bonds** | [**List&lt;BuiltCurveBondFit&gt;**](BuiltCurveBondFit.md) | The fit of each bond, in the order of the constituents of the curve. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string method = "example method";decimal? smoothingLevel = "example smoothingLevel";decimal? rmsYieldError = "example rmsYieldError";decimal? maxYieldError = "example maxYieldError";decimal? roughness = "example roughness";
bool outlierCapReached = //"True";
List<BuiltCurveBondFit> bonds = new List<BuiltCurveBondFit>();

BuiltCurveFitDiagnostics builtCurveFitDiagnosticsInstance = new BuiltCurveFitDiagnostics(
    method: method,
    smoothingLevel: smoothingLevel,
    rmsYieldError: rmsYieldError,
    maxYieldError: maxYieldError,
    iterations: iterations,
    roughness: roughness,
    outlierCapReached: outlierCapReached,
    convergenceSpeed: convergenceSpeed,
    bonds: bonds);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

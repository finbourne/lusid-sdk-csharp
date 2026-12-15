# Lusid.Sdk.Model.BuiltCurveBondFit
How well a curve fitted to bonds prices one of them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Index** | **int** | The position of the bond among the constituents of the curve, from zero. | [optional] 
**Input** | **string** | The bond, by its position and its identifiers. | [optional] 
**Maturity** | **DateTimeOffset** | The date of the last cash flow of the bond. | [optional] 
**PriceResidual** | **decimal** | The dirty price the curve was fitted to less the dirty price the fitted curve gives the bond, per 100 of face value. | [optional] 
**YieldResidual** | **decimal** | The yield at the price the curve was fitted to less the yield at the price the fitted curve gives the bond,  continuously compounded, as a decimal: 0.0001 is one basis point. | [optional] 
**InsideBand** | **bool** | Whether the fitted curve prices the bond inside its band. | [optional] 
**Outlier** | **bool** | Whether the bond was flagged as an outlier and left out of the fit. | [optional] 
**Weight** | **decimal** | The weight the bond carried in the fit: 1, or 0 for a bond flagged as an outlier. | [optional] 
**OutlierDistance** | **decimal?** | When the curve was fitted with excludeOutliers: how far the yield of the bond is from the curve  fitted without it, in band-widths of the bond. A bond further away than the outlier threshold of the curve is flagged as an outlier.  For a bond with no band, or one narrower than a basis point, the unit is the standard deviation the  distance would have by chance, given the scatter of the bonds about the curve. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string input = "example input";decimal? priceResidual = "example priceResidual";decimal? yieldResidual = "example yieldResidual";
bool insideBand = //"True";
bool outlier = //"True";decimal? weight = "example weight";

BuiltCurveBondFit builtCurveBondFitInstance = new BuiltCurveBondFit(
    index: index,
    input: input,
    maturity: maturity,
    priceResidual: priceResidual,
    yieldResidual: yieldResidual,
    insideBand: insideBand,
    outlier: outlier,
    weight: weight,
    outlierDistance: outlierDistance);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

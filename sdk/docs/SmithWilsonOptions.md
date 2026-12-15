# Lusid.Sdk.Model.SmithWilsonOptions
The parameters of a Smith-Wilson extrapolation. The curve itself is used up to the last liquid point.  Past it, the forward rate converges to the ultimate forward rate.  In a rates risk run the curve past the last liquid point is extrapolated again from the bumped curve up to  that point. So a bump at a risk point after the last liquid point moves the rate there by less than the bump.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**UltimateForwardRate** | **decimal** | The long-run rate the curve converges to, annually compounded, as a decimal: 0.033 is 3.3%.  On a rates curve it is the long-run nominal forward rate. On an inflation curve it is the long-run  inflation rate. It is never a real rate. | 
**LastLiquidPoint** | **string** | The maturity up to which the curve itself is used, as a tenor of at least one year, for example 20Y.  It must not be after the last cash flow of the bonds the curve is fitted to.  For more information on tenors, see [Specifying tenors in LUSID](https://support.lusid.com/docs/specifying-tenors-in-lusid) | 
**ConvergenceSpeed** | **decimal?** | The convergence speed. Give this or &#x60;convergencePoint&#x60;, not both. | [optional] 
**ConvergencePoint** | **string** | The maturity by which the forward rate is within one basis point of the ultimate forward rate, as a tenor  after the last liquid point, for example 60Y. The convergence speed used is then the smallest, not below 0.05,  that achieves it. Give this or &#x60;convergenceSpeed&#x60;, not both. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;
decimal ultimateForwardRate = "ultimateForwardRate";

string lastLiquidPoint = "lastLiquidPoint";
string convergencePoint = "example convergencePoint";

SmithWilsonOptions smithWilsonOptionsInstance = new SmithWilsonOptions(
    ultimateForwardRate: ultimateForwardRate,
    lastLiquidPoint: lastLiquidPoint,
    convergenceSpeed: convergenceSpeed,
    convergencePoint: convergencePoint);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

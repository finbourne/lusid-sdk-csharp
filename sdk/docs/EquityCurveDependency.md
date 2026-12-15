# Lusid.Sdk.Model.EquityCurveDependency
For indicating a dependency on an EquityCurve.  E.g. When pricing an EquitySwap one may want to make predictions about the price of the underlying equity at future dates.  If so, that model would declare an EquityCurve dependency so that it could obtain predictions from the EquityCurve.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DependencyType** | **string** | Available values: OpaqueDependency, CashDependency, DiscountingDependency, EquityCurveDependency, EquityVolDependency, FxDependency, FxForwardsDependency, FxVolDependency, IndexProjectionDependency, IrVolDependency, QuoteDependency, Vendor, CalendarDependency, InflationFixingDependency, SpreadCurveDependency. | 
**MarketIdentifier** | **string** | Type of the code identifying the corresponding equity, e.g. ISIN or CUSIP | 
**Code** | **string** | The code identifying the corresponding equity, e.g. US0378331005 if the MarketIdentifier was set to ISIN | 
**CurveType** | **string** | The curve type of the EquityCurve required. E.g. EquityCurveByPrices | 
**Date** | **DateTimeOffset** | The effectiveDate of the entity that this is a dependency for.  Unless there is an obvious date this should be, like for a historic reset, then this is the valuation date. | 

```csharp
using Lusid.Sdk.Model;
using System;

string marketIdentifier = "marketIdentifier";
string code = "code";
string curveType = "curveType";

EquityCurveDependency equityCurveDependencyInstance = new EquityCurveDependency(
    marketIdentifier: marketIdentifier,
    code: code,
    curveType: curveType,
    date: date);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

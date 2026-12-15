# Lusid.Sdk.Model.SpreadCurveReference
Names a stored spread curve (complex market data of type SpreadCurveData) to add to the rates curve that a  market data rule selects, and how much of it to add. Valuation and risk are then computed on the sum, for  the instruments the rule applies to.  The spread curve is found like any other complex market data: by market asset and scope, with the supplier,  price source and quote interval of the rule, latest effective date on or before the valuation date.  If it cannot be found, the valuation of the instruments the rule applies to fails. The curve the rule selects  is never used without its spread curves.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MarketAsset** | **string** | The market asset the spread curve is stored under, for example \&quot;Spread/USD/CORP-A\&quot;. | 
**DataScope** | **string** | The scope the spread curve is stored in. Optional and, if omitted, the data scope of the rule is used. | [optional] 
**Scale** | **decimal?** | A multiplier applied to every spread of the curve before it is added. Optional and, if omitted, 1.  A scale of -1 subtracts the spread curve. It cannot be zero. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string marketAsset = "marketAsset";
string dataScope = "example dataScope";

SpreadCurveReference spreadCurveReferenceInstance = new SpreadCurveReference(
    marketAsset: marketAsset,
    dataScope: dataScope,
    scale: scale);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

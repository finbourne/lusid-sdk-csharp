# Lusid.Sdk.Model.BuildComplexMarketDataRequest
Names a curve to build and read. The curve is named in one of two ways, and exactly one must be given:  by its stored identity (`marketDataId`), or by a recipe and a market data key (`recipeId` and `marketDataKey`).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EffectiveAt** | [**DateTimeOrCutLabel**](DateTimeOrCutLabel.md) | The effective datetime or cut label on which to build the curve. | 
**MarketDataId** | [**ComplexMarketDataId**](ComplexMarketDataId.md) |  | [optional] 
**RecipeId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**MarketDataKey** | **string** | The market data key a pricer would ask for, in full and without wildcards, for example \&quot;Rates.USD.USDOIS\&quot;.  Requires &#x60;recipeId&#x60;. | [optional] 
**MarketDataOverrides** | [**MarketDataOverrides**](MarketDataOverrides.md) |  | [optional] 
**Dates** | **List&lt;DateTimeOffset&gt;** | Further dates at which to read the curve, beyond its own nodes, which are always returned.  Dates and tenors together may number at most 200. | [optional] 
**Tenors** | **List&lt;string&gt;** | Further points at which to read the curve, as tenors from the curve&#39;s base date, for example \&quot;5Y\&quot;.  For more information on tenors, see [Specifying tenors in LUSID](https://support.lusid.com/docs/specifying-tenors-in-lusid)  Dates and tenors together may number at most 200. | [optional] 
**Options** | [**BuiltCurveReadOptions**](BuiltCurveReadOptions.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

DateTimeOrCutLabel effectiveAt = "effectiveAt";
ComplexMarketDataId? marketDataId = new ComplexMarketDataId();

ResourceId? recipeId = new ResourceId();

string marketDataKey = "example marketDataKey";
MarketDataOverrides? marketDataOverrides = new MarketDataOverrides();

List<DateTimeOffset> dates = new List<DateTimeOffset>();
List<string> tenors = new List<string>();
BuiltCurveReadOptions? options = new BuiltCurveReadOptions();


BuildComplexMarketDataRequest buildComplexMarketDataRequestInstance = new BuildComplexMarketDataRequest(
    effectiveAt: effectiveAt,
    marketDataId: marketDataId,
    recipeId: recipeId,
    marketDataKey: marketDataKey,
    marketDataOverrides: marketDataOverrides,
    dates: dates,
    tenors: tenors,
    options: options);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

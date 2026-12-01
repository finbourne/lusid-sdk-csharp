# Lusid.Sdk.Model.IndicativeAmountMetric
The amount a seed amount grows to: the seed amount multiplied by one plus the return over the metric's  window. Without a window that is the return of each period, as for the lookback 'PERIODRETURN', so every  period starts again from the seed amount.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**SeedAmount** | **string** |  | 
**Window** | [**ReturnsMetricWindow**](ReturnsMetricWindow.md) |  | [optional] 
**Type** | **string** | Available values: Return, IndicativeAmount, Volatility. | 
**Alias** | **string** |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string seedAmount = "seedAmount";
ReturnsMetricWindow? window = new ReturnsMetricWindow();

string type = "type";
string alias = "example alias";

IndicativeAmountMetric indicativeAmountMetricInstance = new IndicativeAmountMetric(
    seedAmount: seedAmount,
    window: window,
    type: type,
    alias: alias);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

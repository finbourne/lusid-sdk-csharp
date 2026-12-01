# Lusid.Sdk.Model.FeeCalculationDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Holdings** | [**List&lt;FeeHoldingContribution&gt;**](FeeHoldingContribution.md) | The holdings the calculation base selected, with what each contributed to it. Empty when nothing matched. | 
**Warnings** | **List&lt;string&gt;** | Warnings raised while resolving the calculation base, such as a filter that matched no holdings or an instrument with no notional exposure, each of which resolved to zero rather than failing. | 

```csharp
using Lusid.Sdk.Model;
using System;

List<FeeHoldingContribution> holdings = new List<FeeHoldingContribution>();
List<string> warnings = new List<string>();

FeeCalculationDetails feeCalculationDetailsInstance = new FeeCalculationDetails(
    holdings: holdings,
    warnings: warnings);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

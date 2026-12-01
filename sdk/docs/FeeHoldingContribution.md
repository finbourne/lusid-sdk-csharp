# Lusid.Sdk.Model.FeeHoldingContribution

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**LusidInstrumentId** | **string** | The LUSID instrument identifier of the holding. | 
**SubHoldingKey** | **string** | The holding&#39;s sub-holding keys as comma-separated key&#x3D;value pairs, or null when it has none. | [optional] 
**Measure** | **string** | The measure read from the holding, MarketValue or NotionalExposure, prefixed with &#39;Previous.&#39; when read at the previous valuation point. | 
**Amount** | **decimal** | What the holding contributed to the calculation base, in the fund currency. For a share class fee this is the class&#39;s capital-ratio share of the holding&#39;s value. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string lusidInstrumentId = "lusidInstrumentId";
string subHoldingKey = "example subHoldingKey";
string measure = "measure";decimal? amount = "example amount";

FeeHoldingContribution feeHoldingContributionInstance = new FeeHoldingContribution(
    lusidInstrumentId: lusidInstrumentId,
    subHoldingKey: subHoldingKey,
    measure: measure,
    amount: amount);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

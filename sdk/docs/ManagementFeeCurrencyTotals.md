# Lusid.Sdk.Model.ManagementFeeCurrencyTotals
The management fee totals over the partners charged in one currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Currency** | **string** | The currency these totals are in. | 
**Gross** | **decimal** | The fee before offsets, rounded to the minor unit of the currency the fee is charged in. | 
**Offset** | **decimal** | The offset applied to the fee. | 
**Net** | **decimal** | The fee after offsets. | 
**CarriedForward** | **decimal** | Offset in excess of the fee, carried forward to the next period. | 

```csharp
using Lusid.Sdk.Model;
using System;

string currency = "currency";decimal gross = "gross";
decimal offset = "offset";
decimal net = "net";
decimal carriedForward = "carriedForward";


ManagementFeeCurrencyTotals managementFeeCurrencyTotalsInstance = new ManagementFeeCurrencyTotals(
    currency: currency,
    gross: gross,
    offset: offset,
    net: net,
    carriedForward: carriedForward);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

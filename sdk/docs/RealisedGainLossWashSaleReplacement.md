# Lusid.Sdk.Model.RealisedGainLossWashSaleReplacement
The shares of one acquisition that replaced shares sold at a loss under the US wash sale rule, and the loss  moved into them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**WashSaleId** | **string** |  | [optional] 
**TransactionId** | **string** |  | [optional] 
**TaxLotId** | **string** |  | [optional] 
**AcquisitionDate** | **DateTimeOffset** |  | [optional] 
**DaysFromDisposal** | **int** |  | [optional] 
**Units** | **decimal** |  | [optional] 
**DisallowedLoss** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**AdjustedHoldingStartDate** | **DateTimeOffset** |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string washSaleId = "example washSaleId";
string transactionId = "example transactionId";
string taxLotId = "example taxLotId";decimal? units = "example units";
CurrencyAndAmount? disallowedLoss = new CurrencyAndAmount();


RealisedGainLossWashSaleReplacement realisedGainLossWashSaleReplacementInstance = new RealisedGainLossWashSaleReplacement(
    washSaleId: washSaleId,
    transactionId: transactionId,
    taxLotId: taxLotId,
    acquisitionDate: acquisitionDate,
    daysFromDisposal: daysFromDisposal,
    units: units,
    disallowedLoss: disallowedLoss,
    adjustedHoldingStartDate: adjustedHoldingStartDate);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

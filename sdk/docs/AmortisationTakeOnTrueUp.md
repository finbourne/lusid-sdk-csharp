# Lusid.Sdk.Model.AmortisationTakeOnTrueUp
The true-up a reference amortised cost for a tax lot, such as another system's at take-on, makes on its date:  LUSID's amortised cost for the lot less the reference.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TaxLotId** | **string** |  | [optional] 
**TakeOnDate** | **DateTimeOffset** |  | [optional] 
**Units** | **decimal** |  | [optional] 
**AmortisedCost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**ReferenceAmortisedCost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**TrueUp** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**TrueUpPortfolioCcy** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string taxLotId = "example taxLotId";decimal? units = "example units";
CurrencyAndAmount? amortisedCost = new CurrencyAndAmount();

CurrencyAndAmount? referenceAmortisedCost = new CurrencyAndAmount();

CurrencyAndAmount? trueUp = new CurrencyAndAmount();

CurrencyAndAmount? trueUpPortfolioCcy = new CurrencyAndAmount();


AmortisationTakeOnTrueUp amortisationTakeOnTrueUpInstance = new AmortisationTakeOnTrueUp(
    taxLotId: taxLotId,
    takeOnDate: takeOnDate,
    units: units,
    amortisedCost: amortisedCost,
    referenceAmortisedCost: referenceAmortisedCost,
    trueUp: trueUp,
    trueUpPortfolioCcy: trueUpPortfolioCcy);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

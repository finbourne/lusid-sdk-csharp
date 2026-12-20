# Lusid.Sdk.Model.RecognisedLotAmortisation
The amortisation one tax lot recognised on a recognition date, on the units it held, in the holding currency and  in the portfolio currency at its cost rate, with the lot's acquisition date and the cost of those units.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TaxLotId** | **string** |  | [optional] 
**Units** | **decimal** |  | [optional] 
**Amortisation** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] 
**AmortisationPortfolioCcy** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] 
**AcquisitionDate** | **DateTimeOffset** |  | [optional] 
**Cost** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**CostPortfolioCcy** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string taxLotId = "example taxLotId";decimal? units = "example units";
AmortisationComponents? amortisation = new AmortisationComponents();

AmortisationComponents? amortisationPortfolioCcy = new AmortisationComponents();

CurrencyAndAmount? cost = new CurrencyAndAmount();

CurrencyAndAmount? costPortfolioCcy = new CurrencyAndAmount();


RecognisedLotAmortisation recognisedLotAmortisationInstance = new RecognisedLotAmortisation(
    taxLotId: taxLotId,
    units: units,
    amortisation: amortisation,
    amortisationPortfolioCcy: amortisationPortfolioCcy,
    acquisitionDate: acquisitionDate,
    cost: cost,
    costPortfolioCcy: costPortfolioCcy);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

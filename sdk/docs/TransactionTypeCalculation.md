# Lusid.Sdk.Model.TransactionTypeCalculation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | The type of calculation to perform | 
**Side** | **string** | The side to which the calculation is applied. For a PriceComponents calculation, the optional gross side: the residual is that side&#39;s amount less the total of the price components. Omit it when the type has no residual, such as a distribution. | [optional] 
**Formula** | **string** | The formula used to derive the total consideration amount when it is not provided on the transaction | [optional] 
**TransactionFeeId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**TransactionFeeCapitalisation** | [**TransactionFeeCapitalisation**](TransactionFeeCapitalisation.md) |  | [optional] 
**Units** | **string** | The units the per-unit price component rates are multiplied by. Only valid on PriceComponents calculations. Available values: Transaction (the transaction&#39;s units, the default) or UnitsInIssue (the share class&#39;s units in issue at the valuation point). Available values: Transaction, UnitsInIssue. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string type = "type";
string side = "example side";
string formula = "example formula";
ResourceId? transactionFeeId = new ResourceId();

TransactionFeeCapitalisation? transactionFeeCapitalisation = new TransactionFeeCapitalisation();

string units = "example units";

TransactionTypeCalculation transactionTypeCalculationInstance = new TransactionTypeCalculation(
    type: type,
    side: side,
    formula: formula,
    transactionFeeId: transactionFeeId,
    transactionFeeCapitalisation: transactionFeeCapitalisation,
    units: units);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

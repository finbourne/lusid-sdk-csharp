# Lusid.Sdk.Model.SettlementConfigurationCategory

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Method** | **string** | The method of settlement for the movements of the relevant type(s). A value of Instructed means that such movements can only be settled with a SettlementInstruction. A value of Automatic means that such movements will settle automatically but a SettlementInstruction will still override automatic settlement. Available values: Automatic, Instructed. | [optional] 
**CalculateInstructionToPortfolioRate** | **bool** | An optional flag that allows for the calculation of the instruction to portfolio rate for instructions with settlement category CashSettlement or DeferredCashReceipt, if it is not provided on the settlement instruction. Defaults to false if not specified. | [optional] 
**CalculateInLieuSettlementAmount** | **bool** | An optional flag that allows for the calculation of the in lieu amount for instructions with settlement category CashSettlement or DeferredCashReceipt, if it is not provided on the settlement instruction. Defaults to false if not specified. | [optional] 
**MethodOverride** | [**SettlementConfigurationMethodOverride**](SettlementConfigurationMethodOverride.md) |  | [optional] 
**CalculateTradeDateToSettlementFxPnL** | **bool** | An optional flag that allows for the calculation of the in lieu amount for instructions with settlement category CashSettlement or DeferredCashReceipt, if it is not provided on the settlement instruction. Defaults to false if not specified. | [optional] 
**Tolerance** | [**SettlementConfigurationTolerance**](SettlementConfigurationTolerance.md) |  | [optional] 
**DifferencesHandledBy** | **string** | What handles a difference between the amount due and the amount settled. Can be set on DeferredCashReceipt only. Defaults to SettlementTolerance if not specified. A tolerance cannot be set with a value of WhtReclaimLifecycle. A value given when the portfolio is created is recorded as chosen. On an update, a value is recorded as chosen only if it differs from the one in force. Available values: SettlementTolerance, WhtReclaimLifecycle. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string method = "example method";
bool calculateInstructionToPortfolioRate = //"True";
bool calculateInLieuSettlementAmount = //"True";
SettlementConfigurationMethodOverride? methodOverride = new SettlementConfigurationMethodOverride();

bool calculateTradeDateToSettlementFxPnL = //"True";
SettlementConfigurationTolerance? tolerance = new SettlementConfigurationTolerance();

string differencesHandledBy = "example differencesHandledBy";

SettlementConfigurationCategory settlementConfigurationCategoryInstance = new SettlementConfigurationCategory(
    method: method,
    calculateInstructionToPortfolioRate: calculateInstructionToPortfolioRate,
    calculateInLieuSettlementAmount: calculateInLieuSettlementAmount,
    methodOverride: methodOverride,
    calculateTradeDateToSettlementFxPnL: calculateTradeDateToSettlementFxPnL,
    tolerance: tolerance,
    differencesHandledBy: differencesHandledBy);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

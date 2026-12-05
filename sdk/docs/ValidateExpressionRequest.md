# Lusid.Sdk.Model.ValidateExpressionRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Expression** | **string** | The expression to validate. | 
**ValidateAs** | **string** | The kind of formula field to validate the expression as: Filter, DerivedPropertyFormula, ReconciliationRule, DataQualityRule or CustomDataModelCondition. A DerivedPropertyFormula is checked without knowing which property it derives, so a formula that refers back to that property, directly or through other derived properties, is reported valid but rejected when saved. Available values: Filter, DerivedPropertyFormula, ReconciliationRule, DataQualityRule, CustomDataModelCondition. | 
**EntityType** | **string** | The entity type the expression is evaluated against. For ReconciliationRule this is a reconciliation type: Holding, CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, Instrument, LegalEntity, Portfolio or Person. A custom entity type is named with a &#39;~&#39; prefix. Exactly one of this and relationalDatasetDefinitionId must be specified. | [optional] 
**RelationalDatasetDefinitionId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**ExpectedValueType** | **string** | The value type the expression must resolve to: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList or BooleanList. Filter, DataQualityRule and CustomDataModelCondition only accept Boolean. Available values: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList, BooleanList. | [optional] 
**CustomDataModelId** | [**ResourceId**](ResourceId.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string expression = "expression";
string validateAs = "validateAs";
string entityType = "example entityType";
ResourceId? relationalDatasetDefinitionId = new ResourceId();

string expectedValueType = "example expectedValueType";
ResourceId? customDataModelId = new ResourceId();


ValidateExpressionRequest validateExpressionRequestInstance = new ValidateExpressionRequest(
    expression: expression,
    validateAs: validateAs,
    entityType: entityType,
    relationalDatasetDefinitionId: relationalDatasetDefinitionId,
    expectedValueType: expectedValueType,
    customDataModelId: customDataModelId);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

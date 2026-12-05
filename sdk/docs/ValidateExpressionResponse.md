# Lusid.Sdk.Model.ValidateExpressionResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EntityType** | **string** | The entity type the expression is evaluated against. For ReconciliationRule this is a reconciliation type: Holding, CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, Instrument, LegalEntity, Portfolio or Person. A custom entity type is named with a &#39;~&#39; prefix. Exactly one of this and relationalDatasetDefinitionId must be specified. | [optional] 
**RelationalDatasetDefinitionId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**Expression** | **string** | The expression to validate. | [optional] 
**ValidateAs** | **string** | The kind of formula field to validate the expression as: Filter, DerivedPropertyFormula, ReconciliationRule, DataQualityRule or CustomDataModelCondition. A DerivedPropertyFormula is checked without knowing which property it derives, so a formula that refers back to that property, directly or through other derived properties, is reported valid but rejected when saved. Available values: Filter, DerivedPropertyFormula, ReconciliationRule, DataQualityRule, CustomDataModelCondition. | [optional] 
**ExpectedValueType** | **string** | The value type the expression must resolve to: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList or BooleanList. Filter, DataQualityRule and CustomDataModelCondition only accept Boolean. Available values: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList, BooleanList. | [optional] 
**CustomDataModelId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**IsValid** | **bool** | Whether the expression is valid for the requested usage. | [optional] 
**ResolvedValueType** | **string** | The value type the expression resolves to, when it is one of String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList or BooleanList. Available values: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList, BooleanList. | [optional] 
**Errors** | [**List&lt;ExpressionError&gt;**](ExpressionError.md) | The problems found with the expression, each with where in the expression it arose. Empty when the expression is valid. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string entityType = "example entityType";
ResourceId? relationalDatasetDefinitionId = new ResourceId();

string expression = "example expression";
string validateAs = "example validateAs";
string expectedValueType = "example expectedValueType";
ResourceId? customDataModelId = new ResourceId();

bool isValid = //"True";
string resolvedValueType = "example resolvedValueType";
List<ExpressionError> errors = new List<ExpressionError>();

ValidateExpressionResponse validateExpressionResponseInstance = new ValidateExpressionResponse(
    entityType: entityType,
    relationalDatasetDefinitionId: relationalDatasetDefinitionId,
    expression: expression,
    validateAs: validateAs,
    expectedValueType: expectedValueType,
    customDataModelId: customDataModelId,
    isValid: isValid,
    resolvedValueType: resolvedValueType,
    errors: errors);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

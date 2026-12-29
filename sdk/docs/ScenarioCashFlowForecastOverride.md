# Lusid.Sdk.Model.ScenarioCashFlowForecastOverride
A document a scenario's loaded cash flows are read from on the cash ladder, ahead of the recipe's. A short form of  a recipe's result data rule for UnitResult/Valuation/Cashflows: what it leaves out is taken from the recipe's rule.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DocumentCode** | **string** | The code of the document to read loaded cash flows (UnitResult/Valuation/Cashflows) from. 1 to 64 letters, digits, hyphens or underscores. | 
**Scope** | **string** | The scope of the document in the structured result store. When absent, the scope of the recipe&#39;s rule for UnitResult/Valuation/Cashflows. | [optional] 
**Supplier** | **string** | The supplier of the document, such as Client. When absent, the supplier of the recipe&#39;s rule for UnitResult/Valuation/Cashflows. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string documentCode = "documentCode";
string scope = "example scope";
string supplier = "example supplier";

ScenarioCashFlowForecastOverride scenarioCashFlowForecastOverrideInstance = new ScenarioCashFlowForecastOverride(
    documentCode: documentCode,
    scope: scope,
    supplier: supplier);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

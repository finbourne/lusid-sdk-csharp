# Lusid.Sdk.Model.ScenarioDefinition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Scope** | **string** |  | 
**Code** | **string** |  | 
**DisplayName** | **string** |  | [optional] 
**Description** | **string** |  | [optional] 
**ShortCode** | **string** | A short, memorable identifier for the scenario, for use in reporting. Optional on upsert:  when omitted, reads return a value inferred from the display name (falling back to the  code) rather than null; the inferred value is computed fresh on every read and is never  persisted. When supplied, the value is stored and returned verbatim. Independent of  scenarioType. | [optional] 
**ScenarioType** | **string** | Classifies the scenario. Required on upsert; supported string (enumeration) values are:  [Historical, Regulatory, Hypothetical]. Independent of shortCode. Available values: Historical, Regulatory, Hypothetical. | 
**Shifts** | [**List&lt;ScenarioShiftDefinition&gt;**](ScenarioShiftDefinition.md) |  | [optional] 
**CashFlowRules** | [**List&lt;ScenarioCashFlowRule&gt;**](ScenarioCashFlowRule.md) | What the scenario does to cash flows: a haircut, a delay of the payment date, or both. Rules are read in order and only the first rule that matches a cash flow applies to it. At most 200. Empty when not given. | [optional] 
**LiquiditySchedule** | [**List&lt;LiquidityScheduleRow&gt;**](LiquidityScheduleRow.md) | How fast holdings can be sold or redeemed under the scenario. Rows are read in order and only the first row that matches a holding applies to it. At most 200. Empty when not given. | [optional] 
**CashFlowForecastOverrides** | [**List&lt;ScenarioCashFlowForecastOverride&gt;**](ScenarioCashFlowForecastOverride.md) | Documents this scenario&#39;s loaded cash flows are read from on the cash ladder, in order and ahead of the document the recipe names. At most 10. Empty when not given. | [optional] 
**FactorSeries** | **List&lt;string&gt;** | Series of the pacing factor dataset default/PacingFactors read before series default, in order. At most 10. Empty when not given. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string scope = "scope";
string code = "code";
string displayName = "example displayName";
string description = "example description";
string shortCode = "example shortCode";
string scenarioType = "scenarioType";
List<ScenarioShiftDefinition> shifts = new List<ScenarioShiftDefinition>();
List<ScenarioCashFlowRule> cashFlowRules = new List<ScenarioCashFlowRule>();
List<LiquidityScheduleRow> liquiditySchedule = new List<LiquidityScheduleRow>();
List<ScenarioCashFlowForecastOverride> cashFlowForecastOverrides = new List<ScenarioCashFlowForecastOverride>();
List<string> factorSeries = new List<string>();

ScenarioDefinition scenarioDefinitionInstance = new ScenarioDefinition(
    scope: scope,
    code: code,
    displayName: displayName,
    description: description,
    shortCode: shortCode,
    scenarioType: scenarioType,
    shifts: shifts,
    cashFlowRules: cashFlowRules,
    liquiditySchedule: liquiditySchedule,
    cashFlowForecastOverrides: cashFlowForecastOverrides,
    factorSeries: factorSeries);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

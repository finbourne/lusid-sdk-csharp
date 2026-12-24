# Lusid.Sdk.Model.ScenarioCashFlowRule
What a scenario does to the cash flows it matches: a haircut, a delay of the payment date, or both. Rules are  read in order and only the first rule that matches a cash flow applies to it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RuleId** | **string** | The identifier of the rule, unique within the scenario and compared exactly. Reported on each cash flow the rule applies to. | 
**Filter** | **string** | An instrument filter in the language of a price shift&#39;s filter: eq, neq, gt, gte, lt, lte, in, and and or over name, lusidInstrumentId, assetClass, instrumentDefinition.instrumentType, domCcy, scope, identifiers[...] and properties[Instrument/{scope}/{code}]. When omitted the rule matches every instrument. | [optional] 
**FlowType** | **string** | The name of the cash flow type the rule matches, built in (such as &#39;Coupon&#39;) or the client&#39;s own. When omitted the rule matches every type. | [optional] 
**Direction** | **string** | Which cash flows the rule matches by direction. One of &#39;Receive&#39;, &#39;Pay&#39; or &#39;Both&#39;. Defaults to &#39;Both&#39;. Available values: Both, Receive, Pay. | [optional] 
**HaircutType** | **string** | The form of the haircut. One of &#39;Flat&#39; or &#39;CumulativeAnnualised&#39;, as on a cash flow haircut rule. Requires exactly one of Rate and TermStructure. Available values: CumulativeAnnualised, Flat. | [optional] 
**Rate** | **decimal?** | The haircut rate as a fraction in the range [0, 1]. Requires HaircutType; exactly one of Rate and TermStructure may be given. | [optional] 
**TermStructure** | [**List&lt;CashFlowHaircutTermPoint&gt;**](CashFlowHaircutTermPoint.md) | The haircut rate term structure, with a distinct positive tenor on each point, all in business days (BD), all in days or weeks (D, W), or all in months or years (M, Y). Requires HaircutType; exactly one of Rate and TermStructure may be given. | [optional] 
**Delay** | **string** | How much later each matching payment is made, as a positive tenor such as &#39;3M&#39; or &#39;5BD&#39;, where BD counts weekdays. A rule needs a haircut, a delay or both. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string ruleId = "ruleId";
string filter = "example filter";
string flowType = "example flowType";
string direction = "example direction";
string haircutType = "example haircutType";
List<CashFlowHaircutTermPoint> termStructure = new List<CashFlowHaircutTermPoint>();
string delay = "example delay";

ScenarioCashFlowRule scenarioCashFlowRuleInstance = new ScenarioCashFlowRule(
    ruleId: ruleId,
    filter: filter,
    flowType: flowType,
    direction: direction,
    haircutType: haircutType,
    rate: rate,
    termStructure: termStructure,
    delay: delay);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

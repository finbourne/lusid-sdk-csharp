# Lusid.Sdk.Model.SwingTriggerEvaluation
How a Market swing trigger was evaluated at a valuation point.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Fired** | **bool** | Whether the net cashflow was in the trigger&#39;s direction and above its threshold. | 
**Threshold** | **decimal** | The trigger&#39;s threshold. | 
**Metric** | **string** | What the threshold measured: NetCashflowAbsolute, NetCashflowPctOfNav or DilutionOfNav. | 
**Measure** | **decimal?** | For a DilutionOfNav trigger in the net cashflow&#39;s direction, the dilution of NAV measured, as a percentage of the previous valuation point&#39;s NAV. Absent when it could not be measured, for a trigger against the flow&#39;s direction, and for the other metrics, whose measure is the audit&#39;s netCashflow or netCashflowPctOfNav. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

bool fired = //"True";decimal threshold = "threshold";

string metric = "metric";

SwingTriggerEvaluation swingTriggerEvaluationInstance = new SwingTriggerEvaluation(
    fired: fired,
    threshold: threshold,
    metric: metric,
    measure: measure);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

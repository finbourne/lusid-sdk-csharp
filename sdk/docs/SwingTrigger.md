# Lusid.Sdk.Model.SwingTrigger
When a Market swing fires in one direction: the net cashflow measure and the size it must exceed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | What the threshold measures: NetCashflowAbsolute, the size of the net cashflow in the fund currency; NetCashflowPctOfNav, the net cashflow as a percentage of the previous valuation point&#39;s NAV; or DilutionOfNav, the dilution of NAV the net cashflow causes as a percentage of the previous valuation point&#39;s NAV, which is the flow&#39;s size times the fund&#39;s spread from its struck NAV to the side the flow trades at including notional dealing costs, as a proportion of that side. The dilution is measured once for the fund, so every share class takes the same decision, and it can fire on a day of wide spreads where the same flow would not on a quiet one. NetCashflowPctOfNav and DilutionOfNav triggers do not fire when there is no previous NAV. Available values: NetCashflowAbsolute, NetCashflowPctOfNav, DilutionOfNav. | 
**Threshold** | **decimal** | The size of net cashflow, as a magnitude, the flow must be above for the trigger to fire. Above zero. | 

```csharp
using Lusid.Sdk.Model;
using System;

string type = "type";decimal threshold = "threshold";


SwingTrigger swingTriggerInstance = new SwingTrigger(
    type: type,
    threshold: threshold);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

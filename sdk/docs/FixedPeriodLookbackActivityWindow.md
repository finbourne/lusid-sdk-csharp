# Lusid.Sdk.Model.FixedPeriodLookbackActivityWindow
The activity window whose since bound on each side is that side's effectiveAt less a fixed ISO 8601 period,  the same period on both sides. Stateless, so it is accepted under every effectiveAtProgression.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**LookbackPeriod** | **string** | The period each side&#39;s window reaches back from its effectiveAt. It applies to both sides. An ISO 8601 period of years, months, days, hours, minutes and seconds (P[n]Y[n]M[n]DT[n]H[n]M[n]S), e.g. P1D, P7D, PT12H or PT0.5S. Only the seconds can carry a fraction, to six places. Weeks are not supported: write P7D for P1W. Must be greater than zero, with no negative component. Evaluated in UTC, so P1D is exactly 24 hours. The since bound is exclusive. | 
**WindowType** | **string** | Polymorphic discriminator. Supported types: Contiguous, FixedPeriodLookback, FixedBusinessDayLookback. Contiguous requires effectiveAtProgression Series; the lookback types are accepted under any progression. Available values: Contiguous, FixedPeriodLookback, FixedBusinessDayLookback, Explicit, ClosedPeriod, ContiguousAsAt. | 

```csharp
using Lusid.Sdk.Model;
using System;

string lookbackPeriod = "lookbackPeriod";
string windowType = "windowType";

FixedPeriodLookbackActivityWindow fixedPeriodLookbackActivityWindowInstance = new FixedPeriodLookbackActivityWindow(
    lookbackPeriod: lookbackPeriod,
    windowType: windowType);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

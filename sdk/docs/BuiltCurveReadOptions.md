# Lusid.Sdk.Model.BuiltCurveReadOptions
Conventions for the zero rate and forward rate read off a rates curve. They do not change the curve.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Compounding** | **string** | The compounding of the zero rate. Optional and, if omitted, Continuous.                Supported string (enumeration) values are: [Continuous, Annual, SemiAnnual]. | [optional] 
**ForwardPeriod** | **string** | The period of the forward rate, as a tenor, for example \&quot;6M\&quot;. Optional and, if omitted, 3M. | [optional] 
**DayCount** | **string** | The day count convention that turns dates into times for the zero rate and forward rate, for example  Act365F. Optional and, if omitted, the curve&#39;s own. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string compounding = "example compounding";
string forwardPeriod = "example forwardPeriod";
string dayCount = "example dayCount";

BuiltCurveReadOptions builtCurveReadOptionsInstance = new BuiltCurveReadOptions(
    compounding: compounding,
    forwardPeriod: forwardPeriod,
    dayCount: dayCount);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

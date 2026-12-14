# Lusid.Sdk.Model.BuiltCurveInputDiagnostic
How well a built curve reproduces one of the instruments it was built from.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Input** | **string** | The input instrument, by type and maturity. | [optional] 
**Maturity** | **DateTimeOffset** | The maturity of the input instrument. | [optional] 
**Quote** | **decimal** | The quote given for the instrument. | [optional] 
**BuiltValue** | **decimal** | The value the built curve gives the instrument, on the same terms as the quote. | [optional] 
**Difference** | **decimal** | The built value less the quote. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string input = "example input";decimal? quote = "example quote";decimal? builtValue = "example builtValue";decimal? difference = "example difference";

BuiltCurveInputDiagnostic builtCurveInputDiagnosticInstance = new BuiltCurveInputDiagnostic(
    input: input,
    maturity: maturity,
    quote: quote,
    builtValue: builtValue,
    difference: difference);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

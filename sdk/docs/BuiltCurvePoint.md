# Lusid.Sdk.Model.BuiltCurvePoint
The values of a built curve at one date.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Date** | **DateTimeOffset** | The date of the point. | [optional] 
**Tenor** | **string** | The tenor from the curve&#39;s base date, when the point was asked for as a tenor. | [optional] 
**IsNode** | **bool** | True for one of the curve&#39;s own nodes: the date of one of the inputs it was built from.  False for a point that was asked for. | [optional] 
**Values** | **Dictionary&lt;string, decimal&gt;** | The values at the point, by name. Which names are present depends on the curve family.  Absent when the point could not be read. | [optional] 
**Failure** | **string** | Why the point could not be read, for example a point beyond the last node of a curve whose extrapolation  is None. The other points are unaffected. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string tenor = "example tenor";
bool isNode = //"True";
Dictionary<string, decimal> values = new Dictionary<string, decimal>();
string failure = "example failure";

BuiltCurvePoint builtCurvePointInstance = new BuiltCurvePoint(
    date: date,
    tenor: tenor,
    isNode: isNode,
    values: values,
    failure: failure);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

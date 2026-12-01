# Lusid.Sdk.Model.StringMapPair

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**SourceValue** | **string** | The value to map from. Must be unique within the list (case-sensitive). May be an empty string. | 
**TargetValue** | **string** | The value the sourceValue maps to. May be an empty string. | 

```csharp
using Lusid.Sdk.Model;
using System;

string sourceValue = "sourceValue";
string targetValue = "targetValue";

StringMapPair stringMapPairInstance = new StringMapPair(
    sourceValue: sourceValue,
    targetValue: targetValue);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

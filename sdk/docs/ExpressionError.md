# Lusid.Sdk.Model.ExpressionError
A problem with an expression, with where in the expression it arose.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | The name of the error, as a LUSID error response for the same failure would give it. | [optional] 
**Code** | **int** | The LUSID error code, as a LUSID error response for the same failure would give it. | [optional] 
**Title** | **string** | A short description of the problem. | [optional] 
**Detail** | **string** | A full description of the problem. | [optional] 
**ErrorDetails** | **List&lt;Dictionary&lt;string, string&gt;&gt;** | Any additional information about the problem. A problem with a particular request field gives the field under &#39;field&#39; and the message under &#39;message&#39;. | [optional] 
**Start** | **int?** | The zero-based offset, in UTF-16 code units, of the start of the part of the expression the problem arose in. Null when the problem has no location in the expression, for example when the whole expression resolves to the wrong value type. | [optional] 
**Length** | **int?** | The length, in UTF-16 code units, of the part of the expression the problem arose in. Zero where the expression ends before something it needs. Null exactly when start is null. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string name = "example name";
string title = "example title";
string detail = "example detail";
List<Dictionary<string, string>> errorDetails = new List<Dictionary<string, string>>();

ExpressionError expressionErrorInstance = new ExpressionError(
    name: name,
    code: code,
    title: title,
    detail: detail,
    errorDetails: errorDetails,
    start: start,
    length: length);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

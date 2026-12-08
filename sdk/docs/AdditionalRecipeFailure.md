# Lusid.Sdk.Model.AdditionalRecipeFailure
Why an additional recipe failed while running, with the values the error response of a separate  valuation under that recipe carries.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | The name of the failure, for example &#39;MarketResolverFailure&#39;. | [optional] 
**Code** | **int** | The LUSID error code of the failure. | [optional] 
**HttpStatus** | **int** | The HTTP status a separate valuation under this recipe returns for the failure. | [optional] 
**Title** | **string** | A short description of the failure. | [optional] 
**Detail** | **string** | A longer description of the failure. | [optional] 
**ErrorDetails** | **List&lt;Dictionary&lt;string, string&gt;&gt;** | The items of the failure, each with an &#39;id&#39; and a &#39;detail&#39;. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string name = "example name";
string title = "example title";
string detail = "example detail";
List<Dictionary<string, string>> errorDetails = new List<Dictionary<string, string>>();

AdditionalRecipeFailure additionalRecipeFailureInstance = new AdditionalRecipeFailure(
    name: name,
    code: code,
    httpStatus: httpStatus,
    title: title,
    detail: detail,
    errorDetails: errorDetails);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.SetHoldingsForNavTypesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Successes** | [**Dictionary&lt;string, AdjustHolding&gt;**](AdjustHolding.md) | The NAV types for which holdings were successfully set, keyed by NAV type code. | [optional] 
**Failed** | [**Dictionary&lt;string, ErrorDetail&gt;**](ErrorDetail.md) | The NAV types for which set holdings failed, keyed by NAV type code, with the reason for each failure. | [optional] 
**Links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

Dictionary<string, AdjustHolding> successes = new Dictionary<string, AdjustHolding>();
Dictionary<string, ErrorDetail> failed = new Dictionary<string, ErrorDetail>();
List<Link> links = new List<Link>();

SetHoldingsForNavTypesResponse setHoldingsForNavTypesResponseInstance = new SetHoldingsForNavTypesResponse(
    successes: successes,
    failed: failed,
    links: links);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.SetHoldingsForNavTypesRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NavTypes** | [**List&lt;NavTypeHoldingsRequest&gt;**](NavTypeHoldingsRequest.md) | The holdings to set, one entry per NAV type. Each entry names its NAV type and contains the target holdings and optional reconciliation and movement overrides for it. A NAV type may appear only once. | 

```csharp
using Lusid.Sdk.Model;
using System;

List<NavTypeHoldingsRequest> navTypes = new List<NavTypeHoldingsRequest>();

SetHoldingsForNavTypesRequest setHoldingsForNavTypesRequestInstance = new SetHoldingsForNavTypesRequest(
    navTypes: navTypes);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

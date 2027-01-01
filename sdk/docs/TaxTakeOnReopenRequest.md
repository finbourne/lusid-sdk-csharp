# Lusid.Sdk.Model.TaxTakeOnReopenRequest
A request to reopen a signed-off chargeable gains take-on.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Reason** | **string** | The reason for reopening the take-on. It is kept on the take-on&#39;s history. | 

```csharp
using Lusid.Sdk.Model;
using System;

string reason = "reason";

TaxTakeOnReopenRequest taxTakeOnReopenRequestInstance = new TaxTakeOnReopenRequest(
    reason: reason);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

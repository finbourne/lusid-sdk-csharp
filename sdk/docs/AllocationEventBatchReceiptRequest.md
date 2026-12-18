# Lusid.Sdk.Model.AllocationEventBatchReceiptRequest
The request used to record cash received from several investors against one booked capital call.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Receipts** | [**List&lt;AllocationEventReceiptRequest&gt;**](AllocationEventReceiptRequest.md) | The receipts to record, between 1 and 500. Each carries a reference, and each is from a different investor record. | 

```csharp
using Lusid.Sdk.Model;
using System;

List<AllocationEventReceiptRequest> receipts = new List<AllocationEventReceiptRequest>();

AllocationEventBatchReceiptRequest allocationEventBatchReceiptRequestInstance = new AllocationEventBatchReceiptRequest(
    receipts: receipts);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

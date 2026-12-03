# Lusid.Sdk.Model.CloseComplianceBreachesV3Response
The outcome of closing several compliance breaches: those closed, including any already closed, and those that  could not be closed with the reason.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Values** | [**List&lt;ComplianceBreachV3Response&gt;**](ComplianceBreachV3Response.md) |  | 
**Failed** | [**Dictionary&lt;string, ErrorDetail&gt;**](ErrorDetail.md) |  | 

```csharp
using Lusid.Sdk.Model;
using System;

List<ComplianceBreachV3Response> values = new List<ComplianceBreachV3Response>();
Dictionary<string, ErrorDetail> failed = new Dictionary<string, ErrorDetail>();

CloseComplianceBreachesV3Response closeComplianceBreachesV3ResponseInstance = new CloseComplianceBreachesV3Response(
    values: values,
    failed: failed);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

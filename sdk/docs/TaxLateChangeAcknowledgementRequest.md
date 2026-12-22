# Lusid.Sdk.Model.TaxLateChangeAcknowledgementRequest
A request to acknowledge the late changes to a tax period: the period, the digest of the impact that was read and  the reason the changes are accepted.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TaxPeriod** | **string** | The tax period whose late changes are acknowledged: a calendar year as four digits. | 
**ImpactDigest** | **string** | The impactDigest of the impact that was read with GetTaxLateChangeImpact. The request is refused when it is not the digest of the late changes as they stand now. | 
**Reason** | **string** | The reason the late changes are accepted. It is kept on the acknowledgement. | 

```csharp
using Lusid.Sdk.Model;
using System;

string taxPeriod = "taxPeriod";
string impactDigest = "impactDigest";
string reason = "reason";

TaxLateChangeAcknowledgementRequest taxLateChangeAcknowledgementRequestInstance = new TaxLateChangeAcknowledgementRequest(
    taxPeriod: taxPeriod,
    impactDigest: impactDigest,
    reason: reason);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

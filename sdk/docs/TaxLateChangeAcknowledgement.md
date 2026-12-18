# Lusid.Sdk.Model.TaxLateChangeAcknowledgement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ImpactDigest** | **string** | The digest of the late changes that were acknowledged. | 
**AcknowledgedAt** | **DateTimeOffset** | The asAt the late changes were acknowledged at. | 
**UserId** | **string** | The user who acknowledged the late changes. | 
**Reason** | **string** | The reason given for the acknowledgement. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string impactDigest = "impactDigest";
string userId = "userId";
string reason = "example reason";

TaxLateChangeAcknowledgement taxLateChangeAcknowledgementInstance = new TaxLateChangeAcknowledgement(
    impactDigest: impactDigest,
    acknowledgedAt: acknowledgedAt,
    userId: userId,
    reason: reason);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

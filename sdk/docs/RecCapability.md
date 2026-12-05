# Lusid.Sdk.Model.RecCapability
One operation that the calling user can try on a rec entity, with each of its two gates reported separately.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PermittedByStatus** | **bool** | True if the state of the rec permits the operation. The state can change before the caller tries the operation. | 
**PermittedByEntitlement** | **bool** | True if the calling user holds the entitlement action for the operation. | 

```csharp
using Lusid.Sdk.Model;
using System;

bool permittedByStatus = //"True";
bool permittedByEntitlement = //"True";

RecCapability recCapabilityInstance = new RecCapability(
    permittedByStatus: permittedByStatus,
    permittedByEntitlement: permittedByEntitlement);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

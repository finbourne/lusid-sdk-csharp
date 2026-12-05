# Lusid.Sdk.Model.RecloseClosedPeriodResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VersionAsAt** | **DateTimeOffset?** | The asAt at which every version the re-close wrote was published. Null for a preview, or when nothing changed. | [optional] 
**Changes** | [**List&lt;ReclosedClosedPeriod&gt;**](ReclosedClosedPeriod.md) | Every Closed Period the re-close versions, in effective order: the one re-closed, each later one whose cut-offs it raised, and the first one after those, whose cut-offs are unchanged but whose activity moves back into the re-closed periods. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

List<ReclosedClosedPeriod> changes = new List<ReclosedClosedPeriod>();

RecloseClosedPeriodResponse recloseClosedPeriodResponseInstance = new RecloseClosedPeriodResponse(
    versionAsAt: versionAsAt,
    changes: changes);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

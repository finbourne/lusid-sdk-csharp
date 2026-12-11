# Lusid.Sdk.Model.RecResultAdoptedBy
The later instance that has taken over the review of an open exception, and its latest run that holds it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstanceId** | [**RecInstanceId**](RecInstanceId.md) |  | 
**AsAtInstantiated** | **DateTimeOffset** | The asAtInstantiated of the instance that adopted the result. | 
**RunNumber** | **int** | The latest run of the adopting instance that holds the result. | 
**RunAsAt** | **DateTimeOffset** | The asAt of that run. | 
**CarriedForwardDuration** | **string** | runAsAt minus this result&#39;s own runAsAt, as an ISO 8601 duration. Added to streak.openStreak.age, it gives how long the exception has been outstanding. | 

```csharp
using Lusid.Sdk.Model;
using System;

RecInstanceId instanceId = new RecInstanceId();
string carriedForwardDuration = "carriedForwardDuration";

RecResultAdoptedBy recResultAdoptedByInstance = new RecResultAdoptedBy(
    instanceId: instanceId,
    asAtInstantiated: asAtInstantiated,
    runNumber: runNumber,
    runAsAt: runAsAt,
    carriedForwardDuration: carriedForwardDuration);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

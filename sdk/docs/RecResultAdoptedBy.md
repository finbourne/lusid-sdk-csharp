# Lusid.Sdk.Model.RecResultAdoptedBy
The later instance that has taken over the review of an open exception, and its latest run that holds it.  List an instance's adopted results by review.adoptedBy.instanceId. Test for an adopter with exists or not exists.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstanceId** | [**RecInstanceId**](RecInstanceId.md) |  | 
**AsAtInstantiated** | **DateTimeOffset** | The asAtInstantiated of the instance that adopted the result. Filterable and sortable. A null sorts last in either direction. | 
**RunNumber** | **int** | The latest run of the adopting instance that holds the result. Filterable and sortable. A null sorts last in either direction. | 
**RunAsAt** | **DateTimeOffset** | The asAt of that run. Filterable and sortable. A null sorts last in either direction. | 
**CarriedForwardDuration** | **string** | runAsAt minus this result&#39;s own runAsAt, as an ISO 8601 duration. Added to streak.openStreak.age, it gives how long the exception has been outstanding. Filterable against ISO 8601 durations, such as gt P2D, and sortable. A null sorts last in either direction. | 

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

# Lusid.Sdk.Model.RecInstanceNextAbsent
The first later instance whose latest run did not produce an exception, and that run.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstanceId** | [**RecInstanceId**](RecInstanceId.md) |  | 
**RunNumber** | **int** | The run of that instance that did not produce the exception. | 
**RunAsAt** | **DateTimeOffset** | The asAt datetime of that run, which is when the engine found that the exception was not produced. Filterable. | 
**DatesReconciled** | [**RecDatesReconciled**](RecDatesReconciled.md) |  | 

```csharp
using Lusid.Sdk.Model;
using System;

RecInstanceId instanceId = new RecInstanceId();
RecDatesReconciled datesReconciled = new RecDatesReconciled();

RecInstanceNextAbsent recInstanceNextAbsentInstance = new RecInstanceNextAbsent(
    instanceId: instanceId,
    runNumber: runNumber,
    runAsAt: runAsAt,
    datesReconciled: datesReconciled);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

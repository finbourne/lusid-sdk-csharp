# Lusid.Sdk.Model.RecExceptionCountByClosureType
Closed exception result counts broken down by closure type.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Cleared** | **int** | The number of Cleared results. | 
**Accepted** | **int** | The number of Accepted results. | 
**ForceMatched** | **int** | The number of Force Matched results. | 
**ClosedBySuccessor** | **int** | The number of results closed because a later member of their streak was closed with closeStreak. | 

```csharp
using Lusid.Sdk.Model;
using System;


RecExceptionCountByClosureType recExceptionCountByClosureTypeInstance = new RecExceptionCountByClosureType(
    cleared: cleared,
    accepted: accepted,
    forceMatched: forceMatched,
    closedBySuccessor: closedBySuccessor);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

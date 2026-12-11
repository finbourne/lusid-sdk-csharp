# Lusid.Sdk.Model.RecReviewPreviousInstances
Whether a run takes over the review of open exceptions that earlier, locked instances left behind.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AdoptAndReviewOpenExceptions** | **bool** | Whether each run adopts the open exceptions that earlier, locked instances left behind. An adopted result stays a result of its own instance. The adopting run sets its review status to Required, and the result set of the same rec type counts it in its adopted counts and its review counts. | 
**RecTypes** | **List&lt;string&gt;** | The rec types whose runs adopt. Each must be a rec type the definition reconciles. Null or empty means every rec type of the definition. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

bool adoptAndReviewOpenExceptions = //"True";
List<string> recTypes = new List<string>();

RecReviewPreviousInstances recReviewPreviousInstancesInstance = new RecReviewPreviousInstances(
    adoptAndReviewOpenExceptions: adoptAndReviewOpenExceptions,
    recTypes: recTypes);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

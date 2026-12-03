# Lusid.Sdk.Model.ComplianceBreachV3RunResponse
One compliance run that saw a breach: the run, when it completed, and the result it had for the breach's rule and  portfolio.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RunId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**CompletedAt** | **DateTimeOffset** |  | [optional] 
**Result** | **string** | Available values: Success, Warning, Failure. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId? runId = new ResourceId();

string result = "example result";

ComplianceBreachV3RunResponse complianceBreachV3RunResponseInstance = new ComplianceBreachV3RunResponse(
    runId: runId,
    completedAt: completedAt,
    result: result);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

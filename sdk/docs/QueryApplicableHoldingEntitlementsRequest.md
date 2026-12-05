# Lusid.Sdk.Model.QueryApplicableHoldingEntitlementsRequest
The window of ex dates to report on the holding entitlements of a portfolio, and the optional timeline to build them under.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**WindowStart** | **DateTimeOffset** | The start of the window of ex dates. Entitlements with an ex date before it are not reported. | 
**WindowEnd** | **DateTimeOffset** | The end of the window of ex dates. Entitlements with an ex date after it are not reported. Must not be before the start of the window. | 
**RecipeId** | [**ResourceId**](ResourceId.md) |  | 
**TimelineScope** | **string** | The scope of the timeline to be used when building the holding entitlements. | [optional] 
**TimelineCode** | **string** | The code of the timeline to be used when building the holding entitlements. This can optionally include a colon, followed by the Closed Period Id to use at the head of the timeline, for a timeline with unconfirmed periods. | [optional] 
**ClosedPeriodId** | **string** | The id of the closed period, on the given timeline, to be used when building the holding entitlements. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId recipeId = new ResourceId();
string timelineScope = "example timelineScope";
string timelineCode = "example timelineCode";
string closedPeriodId = "example closedPeriodId";

QueryApplicableHoldingEntitlementsRequest queryApplicableHoldingEntitlementsRequestInstance = new QueryApplicableHoldingEntitlementsRequest(
    windowStart: windowStart,
    windowEnd: windowEnd,
    recipeId: recipeId,
    timelineScope: timelineScope,
    timelineCode: timelineCode,
    closedPeriodId: closedPeriodId);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

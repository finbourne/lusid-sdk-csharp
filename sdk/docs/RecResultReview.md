# Lusid.Sdk.Model.RecResultReview
The per-result review axis: the workflow state and the recorded review decision. Always present,  including on Match and Cross.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | **string** | The review workflow state: NotRequired, Required or Reviewed. The review configuration sets it. A run sets it to Required when a Force Match no longer holds. Available values: NotRequired, Required, Reviewed. | 
**Decision** | **string** | The recorded review decision. Null until a decision is made. Available values: Acknowledge, FixAtSource, FixAsGroup, Accept, ForceMatch, Tolerate. | [optional] 
**DecisionGroup** | [**RecResultDecisionGroup**](RecResultDecisionGroup.md) |  | [optional] 
**AsAtDecided** | **DateTimeOffset?** | When the decision was last recorded or affirmed. Null while there is no decision, and on results decided before this field was introduced until they are next decided or affirmed. Filterable and sortable. A null sorts last in either direction. | [optional] 
**PropagateUntil** | **DateTimeOffset?** | The propagation date given with the decision, or null if none was given. Filterable and sortable. A null sorts last in either direction. | [optional] 
**Propagated** | **bool** | Whether the decision was propagated from the previous instance rather than recorded by a person. Filterable and sortable. | 
**AdoptedBy** | [**RecResultAdoptedBy**](RecResultAdoptedBy.md) |  | [optional] 
**CloseStreak** | **bool** | Whether the standing decision was recorded with closeStreak. False after the decision is cleared and on a propagated decision. Filterable and sortable. | 
**ReviewingInstance** | [**RecResultReviewingInstance**](RecResultReviewingInstance.md) |  | 

```csharp
using Lusid.Sdk.Model;
using System;

string status = "status";
string decision = "example decision";
RecResultDecisionGroup? decisionGroup = new RecResultDecisionGroup();

bool propagated = //"True";
RecResultAdoptedBy? adoptedBy = new RecResultAdoptedBy();

bool closeStreak = //"True";
RecResultReviewingInstance reviewingInstance = new RecResultReviewingInstance();

RecResultReview recResultReviewInstance = new RecResultReview(
    status: status,
    decision: decision,
    decisionGroup: decisionGroup,
    asAtDecided: asAtDecided,
    propagateUntil: propagateUntil,
    propagated: propagated,
    adoptedBy: adoptedBy,
    closeStreak: closeStreak,
    reviewingInstance: reviewingInstance);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.RecResultDecisionUpdate
The decision update within a batch review item. Omitting the object leaves the existing decision  untouched; a null value nullifies it (dissolving any group).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Value** | **string** | The decision value. Null nullifies the decision. Available values: Acknowledge, FixAtSource, FixAsGroup, Accept, ForceMatch, Tolerate. | [optional] 
**Affirm** | **bool** | Whether to affirm an existing decision (e.g. after revisions were requested). | [optional] 
**CoreRulesExcused** | **List&lt;string&gt;** | The ruleNames of the core rules excused by a ForceMatch. Identical on every group member; non-null only for ForceMatch. | [optional] 
**PropagateUntil** | [**DateTimeOrCutLabel**](DateTimeOrCutLabel.md) | A date-time or cut label up to which the decision propagates to later instances. Exclusive: an instance instantiated on it does not receive the decision. Allowed with any decision value, not with affirm or without a value. Must be later than the asAtInstantiated of the result&#39;s instance. Identical on every member of a group decision. Recording a decision again replaces it; omitting it leaves none. | [optional] 
**CloseStreak** | **bool?** | Close the open earlier members of the target&#39;s streak as ClosedBySuccessor too. Allowed only with value Accept or ForceMatch. Defaults to false. Recording the decision again reopens the members it closed. Affirming closes any member that has become eligible since. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string value = "example value";
bool affirm = //"True";
List<string> coreRulesExcused = new List<string>();
DateTimeOrCutLabel propagateUntil = "example propagateUntil";
bool? closeStreak = //"True";

RecResultDecisionUpdate recResultDecisionUpdateInstance = new RecResultDecisionUpdate(
    value: value,
    affirm: affirm,
    coreRulesExcused: coreRulesExcused,
    propagateUntil: propagateUntil,
    closeStreak: closeStreak);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

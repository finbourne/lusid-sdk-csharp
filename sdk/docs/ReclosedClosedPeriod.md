# Lusid.Sdk.Model.ReclosedClosedPeriod

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClosedPeriodId** | **string** | The unique Id of the Closed Period. The ClosedPeriodId, together with the Timeline Scope and Code, uniquely identifies a Closed Period | [optional] 
**Cause** | **string** | Why the Closed Period is versioned. The available values are: Reclosed, CloseAsAtsRaised, PredecessorReclosed. | [optional] 
**Before** | [**ClosedPeriodCutOffs**](ClosedPeriodCutOffs.md) |  | [optional] 
**After** | [**ClosedPeriodCutOffs**](ClosedPeriodCutOffs.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string closedPeriodId = "example closedPeriodId";
string cause = "example cause";
ClosedPeriodCutOffs? before = new ClosedPeriodCutOffs();

ClosedPeriodCutOffs? after = new ClosedPeriodCutOffs();


ReclosedClosedPeriod reclosedClosedPeriodInstance = new ReclosedClosedPeriod(
    closedPeriodId: closedPeriodId,
    cause: cause,
    before: before,
    after: after);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

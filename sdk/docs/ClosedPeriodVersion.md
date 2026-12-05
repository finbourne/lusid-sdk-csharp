# Lusid.Sdk.Model.ClosedPeriodVersion

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VersionAsAt** | **DateTimeOffset** | The asAt at which this version was published. Querying with this asAt reads the Timeline as this version left it. | [optional] 
**Causes** | **List&lt;string&gt;** | Why this version was written. The available values are: Created, Reclosed, CloseAsAtsRaised, PredecessorReclosed, RecloseReverted, PredecessorReverted, PostCloseActivitiesChanged, Renamed, Confirmed, Unconfirmed, StatusChanged, PropertiesChanged, CloseAsAtsChanged, DeemedDisposalsChanged. All but Renamed, Confirmed, Unconfirmed, StatusChanged and PropertiesChanged change what the Closed Period contains. CloseAsAtsChanged is a change of cut-offs whose cause is not known. | [optional] 
**CutOffs** | [**ClosedPeriodCutOffs**](ClosedPeriodCutOffs.md) |  | [optional] 
**Status** | **string** | The status of the Closed Period. | [optional] 
**BranchStatus** | **string** | The branch status of the closed period, e.g. Confirmed/Unconfirmed. | [optional] 
**DisplayName** | **string** | The name of the Closed Period. | [optional] 
**RootClosedPeriodId** | **string** | For a version written by a re-close, the Id of the Closed Period that was re-closed. | [optional] 
**Reason** | **string** | For a version written by a re-close, the reason given for it. | [optional] 
**UserId** | **string** | The Id of the user who made the change. | [optional] 
**RequestId** | **string** | The Id of the request that made the change. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

List<string> causes = new List<string>();
ClosedPeriodCutOffs? cutOffs = new ClosedPeriodCutOffs();

string status = "example status";
string branchStatus = "example branchStatus";
string displayName = "example displayName";
string rootClosedPeriodId = "example rootClosedPeriodId";
string reason = "example reason";
string userId = "example userId";
string requestId = "example requestId";

ClosedPeriodVersion closedPeriodVersionInstance = new ClosedPeriodVersion(
    versionAsAt: versionAsAt,
    causes: causes,
    cutOffs: cutOffs,
    status: status,
    branchStatus: branchStatus,
    displayName: displayName,
    rootClosedPeriodId: rootClosedPeriodId,
    reason: reason,
    userId: userId,
    requestId: requestId);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

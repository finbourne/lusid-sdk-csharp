# Lusid.Sdk.Model.SweepBlocksRequest
A request to sweep blocks, either those specified or all unswept blocks.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BlockIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) | The identifiers of the blocks to sweep. Required unless sweepAll is true, and must not be provided when it is. | [optional] 
**SweepAll** | **bool?** | When true, sweep all unswept blocks. It cannot be set to true when blockIds are set. | [optional] 
**LatestAllowableModificationTime** | **string** | Timestamp, cut label or tenor. A block can only be swept if it was created, and none of its executions or allocations were modified, at or before this time. A tenor is relative to the current time, for example &#39;1D&#39; means one day ago. A business day tenor, for example &#39;1BD&#39;, requires calendarId. A tenor cannot go back further than 1 January 1900. For more information on tenors, see [Specifying tenors in LUSID](https://support.lusid.com/docs/specifying-tenors-in-lusid) | 
**CalendarId** | [**ResourceId**](ResourceId.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

List<ResourceId> blockIds = new List<ResourceId>();
bool? sweepAll = //"True";
string latestAllowableModificationTime = "latestAllowableModificationTime";
ResourceId? calendarId = new ResourceId();


SweepBlocksRequest sweepBlocksRequestInstance = new SweepBlocksRequest(
    blockIds: blockIds,
    sweepAll: sweepAll,
    latestAllowableModificationTime: latestAllowableModificationTime,
    calendarId: calendarId);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

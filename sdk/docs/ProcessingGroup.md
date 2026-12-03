# Lusid.Sdk.Model.ProcessingGroup

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Href** | **string** | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] 
**Id** | [**ResourceId**](ResourceId.md) |  | 
**DisplayName** | **string** | The name of the Processing Group. | [optional] 
**Description** | **string** | A description for the Processing Group. | [optional] 
**Schedule** | [**ProcessingGroupSchedule**](ProcessingGroupSchedule.md) |  | [optional] 
**ScheduleLines** | [**List&lt;ProcessingGroupSchedule&gt;**](ProcessingGroupSchedule.md) | The schedule lines of the Processing Group, each with its own effectiveFrom / effectiveAt, dates rule, times of day and NAV production stage. Their NAV points are unioned, and the same instant from two lines counts once, at the more advanced NAV production stage. Give either this or schedule, not both. | [optional] 
**VarTimeZone** | **string** | The IANA time zone (tzdb id, e.g. Europe/London) the times of day of every schedule line are local to. Required when the schedule lines have times of day; without them each date runs at UTC midnight. Defaults to the time zone of schedule when that is given. | [optional] 
**DateExceptions** | **List&lt;string&gt;** | Local dates (yyyy-MM-dd) in the time zone on which the Processing Group does not run, and, on a group with times of day, local date-times (yyyy-MM-ddTHH:mm) of single NAV points it skips. A date-time must match a scheduled NAV point. Defaults to the date exceptions of schedule when that is given. | [optional] 
**ExtraNavPoints** | [**List&lt;ProcessingGroupExtraNavPoint&gt;**](ProcessingGroupExtraNavPoint.md) | One-off NAV points the Processing Group runs at in addition to its schedule lines, e.g. 24 December also at 16:00. Each must not already be scheduled. | [optional] 
**MemberOverrides** | [**List&lt;ProcessingGroupMemberOverride&gt;**](ProcessingGroupMemberOverride.md) | Member-level changes to the NAV points, each for one fund and NAV type at a local date and optional time in the time zone. An Add gives the member an extra NAV point, at which only the members added there are due, and still adds it where a date exception removes the point for everyone. A Remove leaves the member out at that point, or at every point on the local date when no time is given. The fund and NAV type must be a member of the group on the date, a Remove must remove a scheduled NAV point, and one member and point can have only one override. | [optional] 
**ReferenceListId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**WorkflowId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**ResolvedReferenceList** | [**ReferenceList**](ReferenceList.md) |  | [optional] 
**RunAsUserId** | **string** | The id of the user every run the Processing Group starts executes as, typically a service user. Required while a workflow is linked, and cannot be removed while one is. | [optional] 
**ListExceptionFilter** | **string** | A filter selecting reference list items to exclude whenever this Processing Group resolves its reference list. Optional. | [optional] 
**VarVersion** | [**ModelVersion**](ModelVersion.md) |  | [optional] 
**Links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string href = "example href";
ResourceId id = new ResourceId();
string displayName = "example displayName";
string description = "example description";
ProcessingGroupSchedule? schedule = new ProcessingGroupSchedule();

List<ProcessingGroupSchedule> scheduleLines = new List<ProcessingGroupSchedule>();
string varTimeZone = "example varTimeZone";
List<string> dateExceptions = new List<string>();
List<ProcessingGroupExtraNavPoint> extraNavPoints = new List<ProcessingGroupExtraNavPoint>();
List<ProcessingGroupMemberOverride> memberOverrides = new List<ProcessingGroupMemberOverride>();
ResourceId? referenceListId = new ResourceId();

ResourceId? workflowId = new ResourceId();

ReferenceList? resolvedReferenceList = new ReferenceList();

string runAsUserId = "example runAsUserId";
string listExceptionFilter = "example listExceptionFilter";
ModelVersion? varVersion = new ModelVersion();

List<Link> links = new List<Link>();

ProcessingGroup processingGroupInstance = new ProcessingGroup(
    href: href,
    id: id,
    displayName: displayName,
    description: description,
    schedule: schedule,
    scheduleLines: scheduleLines,
    varTimeZone: varTimeZone,
    dateExceptions: dateExceptions,
    extraNavPoints: extraNavPoints,
    memberOverrides: memberOverrides,
    referenceListId: referenceListId,
    workflowId: workflowId,
    resolvedReferenceList: resolvedReferenceList,
    runAsUserId: runAsUserId,
    listExceptionFilter: listExceptionFilter,
    varVersion: varVersion,
    links: links);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.AllocationMapRequest
The request used to create or update an Allocation Map.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | **string** | The code of the Allocation Map. | 
**Name** | **string** | The display name of the Allocation Map. | 
**Description** | **string** | An optional description for the Allocation Map. | [optional] 
**StructureMemberId** | [**ResourceId**](ResourceId.md) |  | 
**InheritsFrom** | [**ResourceId**](ResourceId.md) |  | [optional] 
**Participants** | [**AllocationMapParticipants**](AllocationMapParticipants.md) |  | [optional] 
**BasisByEventType** | [**List&lt;AllocationMapEventBasis&gt;**](AllocationMapEventBasis.md) | The basis on which each kind of allocation event is shared between the participants. At most one entry per event type and component; an entry without a component is the default for the event type. | [optional] 
**RoundingPartnerLine** | **string** | The investor record that takes every minor unit left over when the shares of an event are rounded. Absent means the leftover is spread one minor unit at a time over the largest remainders. | [optional] 
**IlpaTransactionTypes** | [**List&lt;AllocationMapIlpaTransactionType&gt;**](AllocationMapIlpaTransactionType.md) | The ILPA transaction types the map reports particular kinds of allocation event under, where they differ from the default for the event type and component. At most one entry per event type and component; an entry without a component is the default for the event type. Every value must be one the system IlpaTransactionType data type lists. | [optional] 
**ExcuseCapMultiple** | **decimal?** | How far above its pro-rata share of a call a line may be taken when other participants are excused, as a multiple of that share: the LPA&#39;s over-call cap. At least 1. Absent means the platform default of 1.25. Not applied to Default events, whose overcall is capped by defaultOvercallCapPct. | [optional] 
**DefaultOvercallCapPct** | **decimal?** | The most a line may be overcalled for a Default, as a percentage of its own share of the defaulted call: 50 means a line called 400,000 on the defaulted call takes at most 200,000 of the shortfall. Above 0 and at most 100. Absent means no cap beyond the line&#39;s uncalled commitment. What no line can take stays with the defaulter as the Default&#39;s uncoveredShortfall. | [optional] 
**EffectiveAt** | **DateTimeOffset?** | The effective datetime from which the Allocation Map applies. On create, defaults to the beginning of time if not specified, so that the map is visible at every effective datetime. On update of an existing Allocation Map it is required, in the body or as the effectiveAt query parameter, so that a change is never back-dated or forward-dated by accident. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string code = "code";
string name = "name";
string description = "example description";
ResourceId structureMemberId = new ResourceId();
ResourceId? inheritsFrom = new ResourceId();

AllocationMapParticipants? participants = new AllocationMapParticipants();

List<AllocationMapEventBasis> basisByEventType = new List<AllocationMapEventBasis>();
string roundingPartnerLine = "example roundingPartnerLine";
List<AllocationMapIlpaTransactionType> ilpaTransactionTypes = new List<AllocationMapIlpaTransactionType>();

AllocationMapRequest allocationMapRequestInstance = new AllocationMapRequest(
    code: code,
    name: name,
    description: description,
    structureMemberId: structureMemberId,
    inheritsFrom: inheritsFrom,
    participants: participants,
    basisByEventType: basisByEventType,
    roundingPartnerLine: roundingPartnerLine,
    ilpaTransactionTypes: ilpaTransactionTypes,
    excuseCapMultiple: excuseCapMultiple,
    defaultOvercallCapPct: defaultOvercallCapPct,
    effectiveAt: effectiveAt);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

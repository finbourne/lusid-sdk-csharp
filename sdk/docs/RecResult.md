# Lusid.Sdk.Model.RecResult
An individual reconciliation result — the aggregate result for a set of core rule values within a  rec type, with its type/status, review and exception axes, rule values and item-level detail.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The id of the result within its instance: its rec type, result type and result number, e.g. &#39;Holding-break-3&#39;. Unique within the instance, and kept across its runs for as long as the result keeps its result type. | 
**ResultNumber** | **int** | The result&#39;s number within its result type. Kept across runs while the result keeps its type; never reused once assigned. | 
**FirstRunSeen** | **int** | The run in which the result was first assigned its id. | 
**AsAtFirstSeen** | **DateTimeOffset** | The runAsAt of the run in which the result first appeared in its instance, the run numbered firstRunSeen. Written once: re-runs leave it unchanged. | 
**RecType** | **string** | The type of rec that the result belongs to (e.g. Holding). Available values: Holding, CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, External, Instrument, LegalEntity, Portfolio, CustomEntity, Person. | 
**ExternalRecTypeName** | **string** | The client&#39;s name for an External rec type, as stamped from the matching ruleset&#39;s externalRecType when the run executed. Null for native rec types. Filterable. | [optional] 
**CustomEntityType** | **string** | The name of the custom entity type, which starts with ~. Set when the rec type is CustomEntity and null for every other rec type. Filterable. | [optional] 
**InstanceId** | [**RecInstanceId**](RecInstanceId.md) |  | 
**AsAtInstantiated** | **DateTimeOffset** | The asAt datetime at which the instance was first created. | 
**RecDefinitionId** | [**ResourceId**](ResourceId.md) |  | 
**RecDefinitionDisplayName** | **string** | The display name of the rec definition the rec was instantiated for, as it stood as-at instantiation. Not re-synchronised if the definition is later renamed. | 
**RunNumber** | **int** | The run number within the instance. Increments with each re-run. | 
**RunAsAt** | **DateTimeOffset** | The asAt datetime at which the run happened. | 
**DatesReconciled** | [**RecDatesReconciled**](RecDatesReconciled.md) |  | 
**ResultType** | **string** | The type of result. Exceptions: PartialMatch, PartialCross, Break. Non-exceptions: Match, Cross. Available values: Match, Cross, PartialMatch, PartialCross, Break. | 
**ResultCardinality** | **string** | The item cardinality of the result, read left to right (e.g. OneToOne, ManyToNone). Available values: OneToOne, OneToMany, ManyToOne, ManyToMany, OneToNone, ManyToNone, NoneToOne, NoneToMany, NoneToNone. | 
**ResultLifeCycle** | **string** | The run-over-run change in the result, evaluated each run against the prior run. Available values: New, Unchanged, Changed, Cleared. | 
**Exception** | [**RecResultException**](RecResultException.md) |  | [optional] 
**Review** | [**RecResultReview**](RecResultReview.md) |  | 
**CoreRules** | [**List&lt;CoreRuleValues&gt;**](CoreRuleValues.md) | The core matching rules and the values that pin this result to its reconciled position. | 
**AggregateRules** | [**List&lt;AggregateRuleValues&gt;**](AggregateRuleValues.md) | The aggregate matching rules and their measured values. | 
**SupplementalAttributes** | [**List&lt;SupplementalAttributeValues&gt;**](SupplementalAttributeValues.md) | Additional attribute values carried on the result for context. Do not contribute to matching or the result id. | 
**Items** | [**RecResultItemDetails**](RecResultItemDetails.md) |  | 
**LinkedResults** | [**List&lt;RecLinkedResult&gt;**](RecLinkedResult.md) | Results of other rec types whose items share an identifier with this result&#39;s items, established by the linking pass of the instance named in linkedInInstance over that instance&#39;s own results and the open exceptions it had adopted from earlier instances. Only exceptions link, and only to exceptions; symmetric. The same pair may appear once per instance that linked it. Set at the end of each run, so empty until then. | 
**Comments** | [**List&lt;RecUserComment&gt;**](RecUserComment.md) | User-authored comments attached to the result. Carried forward across runs. | 
**Streak** | [**RecResultStreak**](RecResultStreak.md) |  | [optional] 
**Properties** | [**Dictionary&lt;string, PerpetualProperty&gt;**](PerpetualProperty.md) | Properties in the RecResult domain. Filterable and sortable. Always includes the properties the matching ruleset populates, with a null value where the result holds none yet. | [optional] 
**AssignedUser** | **string** | The LUSID user id assigned to the result. | [optional] 
**AssignedRole** | **string** | The LUSID IAM role id assigned to the result. | [optional] 
**CurrentUserCapabilities** | [**Dictionary&lt;string, RecCapability&gt;**](RecCapability.md) | The review operations that the calling user can try on the result, keyed by name: provideReviewDecision, assign and annotate. Every key is always present. Evaluated for the calling user at the asAt of the response, so it cannot be filtered or sorted on. A batch response uses the latest asAt. The endpoint for each operation checks its gates again. | 
**Href** | **string** | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] 
**VarVersion** | [**ModelVersion**](ModelVersion.md) |  | [optional] 
**Links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string id = "id";
string recType = "recType";
string externalRecTypeName = "example externalRecTypeName";
string customEntityType = "example customEntityType";
RecInstanceId instanceId = new RecInstanceId();
ResourceId recDefinitionId = new ResourceId();
string recDefinitionDisplayName = "recDefinitionDisplayName";
RecDatesReconciled datesReconciled = new RecDatesReconciled();
string resultType = "resultType";
string resultCardinality = "resultCardinality";
string resultLifeCycle = "resultLifeCycle";
RecResultException? exception = new RecResultException();

RecResultReview review = new RecResultReview();
List<CoreRuleValues> coreRules = new List<CoreRuleValues>();
List<AggregateRuleValues> aggregateRules = new List<AggregateRuleValues>();
List<SupplementalAttributeValues> supplementalAttributes = new List<SupplementalAttributeValues>();
RecResultItemDetails items = new RecResultItemDetails();
List<RecLinkedResult> linkedResults = new List<RecLinkedResult>();
List<RecUserComment> comments = new List<RecUserComment>();
RecResultStreak? streak = new RecResultStreak();

Dictionary<string, PerpetualProperty> properties = new Dictionary<string, PerpetualProperty>();
string assignedUser = "example assignedUser";
string assignedRole = "example assignedRole";
Dictionary<string, RecCapability> currentUserCapabilities = new Dictionary<string, RecCapability>();
string href = "example href";
ModelVersion? varVersion = new ModelVersion();

List<Link> links = new List<Link>();

RecResult recResultInstance = new RecResult(
    id: id,
    resultNumber: resultNumber,
    firstRunSeen: firstRunSeen,
    asAtFirstSeen: asAtFirstSeen,
    recType: recType,
    externalRecTypeName: externalRecTypeName,
    customEntityType: customEntityType,
    instanceId: instanceId,
    asAtInstantiated: asAtInstantiated,
    recDefinitionId: recDefinitionId,
    recDefinitionDisplayName: recDefinitionDisplayName,
    runNumber: runNumber,
    runAsAt: runAsAt,
    datesReconciled: datesReconciled,
    resultType: resultType,
    resultCardinality: resultCardinality,
    resultLifeCycle: resultLifeCycle,
    exception: exception,
    review: review,
    coreRules: coreRules,
    aggregateRules: aggregateRules,
    supplementalAttributes: supplementalAttributes,
    items: items,
    linkedResults: linkedResults,
    comments: comments,
    streak: streak,
    properties: properties,
    assignedUser: assignedUser,
    assignedRole: assignedRole,
    currentUserCapabilities: currentUserCapabilities,
    href: href,
    varVersion: varVersion,
    links: links);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

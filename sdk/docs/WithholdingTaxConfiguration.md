# Lusid.Sdk.Model.WithholdingTaxConfiguration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Href** | **string** | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] 
**Id** | [**ResourceId**](ResourceId.md) |  | 
**AnomalyDataset** | [**ResourceId**](ResourceId.md) |  | 
**MainDataset** | [**ResourceId**](ResourceId.md) |  | 
**SourcePriority** | **List&lt;string&gt;** | The rule sources in priority order, most preferred first. Optional: a single-source customer configures none and loads its rate rows without a ruleSource, in which case no source filter is applied and specificity alone decides. | [optional] 
**ValueSources** | [**List&lt;WithholdingTaxValueSource&gt;**](WithholdingTaxValueSource.md) | One declaration per customer-defined matching dimension across both datasets, naming where the engine reads that dimension&#39;s value from. A dataset column name cannot imply a storage location, so a declaration is required for every customer dimension: an unmapped dimension is never supplied by the matching request, so no row ever matches on it and the customer silently gets a broader rate than they configured. No declaration is required for taxCountry or profileType, which the engine fills from the waterfall, nor for ruleSource, which is compared against SourcePriority. | [optional] 
**VarVersion** | [**ModelVersion**](ModelVersion.md) |  | [optional] 
**ClaimDeadlineDataset** | [**ResourceId**](ResourceId.md) |  | [optional] 
**DefaultReviewTeam** | **string** | The team that owns a new withholding tax reclaim review. Optional. A team is a label of at most 64 characters. It starts with a letter or a digit, and after that it has only letters, digits, single spaces and the characters &amp; . _ - ( ). A letter or a digit can carry combining marks, such as an accent written as a separate mark. A name cannot end with a space, and characters above U+FFFF are not accepted. | [optional] 
**OtherReviewTeams** | **List&lt;string&gt;** | The other teams that a withholding tax reclaim review can be assigned to. Optional, and at most 50. Each name keeps the rules of the default review team&#39;s name. They need a default review team, and no team may appear twice across the two, whatever the case of its letters or the form of its accents. | [optional] 
**DeMinimisCutOffDataset** | [**ResourceId**](ResourceId.md) |  | [optional] 
**Links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string href = "example href";
ResourceId id = new ResourceId();
ResourceId anomalyDataset = new ResourceId();
ResourceId mainDataset = new ResourceId();
List<string> sourcePriority = new List<string>();
List<WithholdingTaxValueSource> valueSources = new List<WithholdingTaxValueSource>();
ModelVersion? varVersion = new ModelVersion();

ResourceId? claimDeadlineDataset = new ResourceId();

string defaultReviewTeam = "example defaultReviewTeam";
List<string> otherReviewTeams = new List<string>();
ResourceId? deMinimisCutOffDataset = new ResourceId();

List<Link> links = new List<Link>();

WithholdingTaxConfiguration withholdingTaxConfigurationInstance = new WithholdingTaxConfiguration(
    href: href,
    id: id,
    anomalyDataset: anomalyDataset,
    mainDataset: mainDataset,
    sourcePriority: sourcePriority,
    valueSources: valueSources,
    varVersion: varVersion,
    claimDeadlineDataset: claimDeadlineDataset,
    defaultReviewTeam: defaultReviewTeam,
    otherReviewTeams: otherReviewTeams,
    deMinimisCutOffDataset: deMinimisCutOffDataset,
    links: links);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

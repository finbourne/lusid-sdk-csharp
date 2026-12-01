# Lusid.Sdk.Model.MatchingRuleset

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | [**ResourceId**](ResourceId.md) |  | 
**DisplayName** | **string** | The name of the matching ruleset. | 
**RecType** | **string** | The type of reconciliation to perform. External reconciles non-native data on both sides, described by the datasetSchemas and the externalRecType. A custom entity type is written as its name, which starts with ~. Available values: Holding, CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, External, Instrument, LegalEntity, Portfolio, Person. | 
**ExternalRecType** | [**ExternalRecType**](ExternalRecType.md) |  | [optional] 
**DatasetSchemas** | [**RecDatasetSchemas**](RecDatasetSchemas.md) |  | 
**Filters** | [**GroupReconciliationFilters**](GroupReconciliationFilters.md) |  | [optional] 
**CoreRules** | [**List&lt;CoreMatchingRule&gt;**](CoreMatchingRule.md) | The core comparison rules evaluated as derivation formulae against each side of the reconciliation. | 
**AggregateRules** | [**List&lt;AggregateMatchingRule&gt;**](AggregateMatchingRule.md) | The aggregate comparison rules evaluated as derivation formulae against values on each side of the reconciliation and operation to aggregate those values. | 
**CoreTolerances** | [**List&lt;ToleranceBase&gt;**](ToleranceBase.md) | Tolerance configurations applied to core rule matching, in the specified order. | [optional] 
**AggregateTolerances** | [**List&lt;ToleranceBase&gt;**](ToleranceBase.md) | Tolerance configurations applied to aggregate rule matching. | [optional] 
**AllowPartialMatching** | **bool** | Whether to permit partial matches when applying rules. Optional, defaults to true if a value is not provided. | [optional] 
**SupplementalAttributes** | [**List&lt;SupplementalAttribute&gt;**](SupplementalAttribute.md) | Supplemental attributes that decorate reconciliation results with additional values without participating in the reconciliation itself. Each attribute&#39;s formulas are compiled and evaluated as a rule&#39;s are, so both must return the same value type. | [optional] 
**WritebackConfigurations** | [**List&lt;WritebackConfiguration&gt;**](WritebackConfiguration.md) | The writeback suggestions generated against this ruleset&#39;s results. Suggestions are made at item level on target-side items only, and are suggestions only: a user is expected to review them before acting. Optional, and may be empty. | [optional] 
**PopulateResultProperties** | [**List&lt;PopulateResultProperty&gt;**](PopulateResultProperty.md) | The RecResult properties to populate on this ruleset&#39;s results, each from a formula over the result. Optional, and may be empty; at most 20. | [optional] 
**Href** | **string** | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] 
**VarVersion** | [**ModelVersion**](ModelVersion.md) |  | [optional] 
**Links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId id = new ResourceId();
string displayName = "displayName";
string recType = "recType";
ExternalRecType? externalRecType = new ExternalRecType();

RecDatasetSchemas datasetSchemas = new RecDatasetSchemas();
GroupReconciliationFilters? filters = new GroupReconciliationFilters();

List<CoreMatchingRule> coreRules = new List<CoreMatchingRule>();
List<AggregateMatchingRule> aggregateRules = new List<AggregateMatchingRule>();
List<ToleranceBase> coreTolerances = new List<ToleranceBase>();
List<ToleranceBase> aggregateTolerances = new List<ToleranceBase>();
bool allowPartialMatching = //"True";
List<SupplementalAttribute> supplementalAttributes = new List<SupplementalAttribute>();
List<WritebackConfiguration> writebackConfigurations = new List<WritebackConfiguration>();
List<PopulateResultProperty> populateResultProperties = new List<PopulateResultProperty>();
string href = "example href";
ModelVersion? varVersion = new ModelVersion();

List<Link> links = new List<Link>();

MatchingRuleset matchingRulesetInstance = new MatchingRuleset(
    id: id,
    displayName: displayName,
    recType: recType,
    externalRecType: externalRecType,
    datasetSchemas: datasetSchemas,
    filters: filters,
    coreRules: coreRules,
    aggregateRules: aggregateRules,
    coreTolerances: coreTolerances,
    aggregateTolerances: aggregateTolerances,
    allowPartialMatching: allowPartialMatching,
    supplementalAttributes: supplementalAttributes,
    writebackConfigurations: writebackConfigurations,
    populateResultProperties: populateResultProperties,
    href: href,
    varVersion: varVersion,
    links: links);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

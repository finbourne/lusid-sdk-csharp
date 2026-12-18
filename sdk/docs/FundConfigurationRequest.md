# Lusid.Sdk.Model.FundConfigurationRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | **string** |  | 
**DisplayName** | **string** | The name of the Fund. | [optional] 
**Description** | **string** | A description for the Fund. | [optional] 
**DealingFilters** | [**List&lt;ComponentFilter&gt;**](ComponentFilter.md) | The set of filters used to decide which JE lines are included in the dealing. | [optional] 
**PnlFilters** | [**List&lt;ComponentFilter&gt;**](ComponentFilter.md) | The set of filters used to decide which JE lines are included in the PnL. | [optional] 
**BackOutFilters** | [**List&lt;ComponentFilter&gt;**](ComponentFilter.md) | The set of filters used to decide which JE lines are included in the back outs. | [optional] 
**ExternalFeeFilters** | [**List&lt;ExternalFeeComponentFilter&gt;**](ExternalFeeComponentFilter.md) | The set of filters used to decide which JE lines are used for inputting fees from an external source. | [optional] 
**BucketSets** | [**List&lt;BucketSetDefinition&gt;**](BucketSetDefinition.md) | The ordered set of component bucket set definitions for this fund configuration. Each bucket set defines how JE lines are grouped into buckets at VP finalisation. A change is refused while a Fee of a Fund that uses this fund configuration reads a bucket the change would remove, or would have it read from another bucket set. | [optional] 
**Properties** | [**Dictionary&lt;string, Property&gt;**](Property.md) | A set of properties for the Fund Configuration. | [optional] 
**ApportionmentBucketSet** | **string** | The code of the bucket set definition within this fund configuration that is designated as the apportionment bucket set. Must reference a BucketSetDefinition code within the BucketSets collection. Required when the fund configuration has bucket sets. | [optional] 
**ApportionmentMethodProperty** | [**ApportionmentMethodProperty**](ApportionmentMethodProperty.md) |  | [optional] 
**PartnershipAccounting** | [**PartnershipAccountingConfiguration**](PartnershipAccountingConfiguration.md) |  | [optional] 
**FundTerms** | [**FundTerms**](FundTerms.md) |  | [optional] 
**Closings** | [**List&lt;FundClosing&gt;**](FundClosing.md) | The register of fund closings (first close, subsequent closes, final close) for partnership funds using this configuration. | [optional] 
**SplitMappings** | [**List&lt;SplitMapping&gt;**](SplitMapping.md) | How transactions are split into price components, by transaction class. Each mapping names the transaction classes it applies to, the bucket set whose per-unit values give the rates, and the buckets to split out. A transaction whose type requests a split but whose class has no mapping is not split. | [optional] 
**BucketSetMappings** | **Dictionary&lt;string, string&gt;** | Maps a usage that LUSID knows, for example UKCorporationTax, to the code of the bucket set on this FundConfiguration that serves it. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string code = "code";
string displayName = "example displayName";
string description = "example description";
List<ComponentFilter> dealingFilters = new List<ComponentFilter>();
List<ComponentFilter> pnlFilters = new List<ComponentFilter>();
List<ComponentFilter> backOutFilters = new List<ComponentFilter>();
List<ExternalFeeComponentFilter> externalFeeFilters = new List<ExternalFeeComponentFilter>();
List<BucketSetDefinition> bucketSets = new List<BucketSetDefinition>();
Dictionary<string, Property> properties = new Dictionary<string, Property>();
string apportionmentBucketSet = "example apportionmentBucketSet";
ApportionmentMethodProperty? apportionmentMethodProperty = new ApportionmentMethodProperty();

PartnershipAccountingConfiguration? partnershipAccounting = new PartnershipAccountingConfiguration();

FundTerms? fundTerms = new FundTerms();

List<FundClosing> closings = new List<FundClosing>();
List<SplitMapping> splitMappings = new List<SplitMapping>();
Dictionary<string, string> bucketSetMappings = new Dictionary<string, string>();

FundConfigurationRequest fundConfigurationRequestInstance = new FundConfigurationRequest(
    code: code,
    displayName: displayName,
    description: description,
    dealingFilters: dealingFilters,
    pnlFilters: pnlFilters,
    backOutFilters: backOutFilters,
    externalFeeFilters: externalFeeFilters,
    bucketSets: bucketSets,
    properties: properties,
    apportionmentBucketSet: apportionmentBucketSet,
    apportionmentMethodProperty: apportionmentMethodProperty,
    partnershipAccounting: partnershipAccounting,
    fundTerms: fundTerms,
    closings: closings,
    splitMappings: splitMappings,
    bucketSetMappings: bucketSetMappings);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

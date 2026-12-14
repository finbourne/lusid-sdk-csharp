# Lusid.Sdk.Model.UpdateValuationPointRequest
A definition for the period you wish to close

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ValuationPointCode** | **string** | Unique code for the Valuation Point. | 
**Variant** | **string** | Optional variant code. Only required when it is necessary to choose between scenarios with multiple estimates. | [optional] 
**Name** | **string** | Identifiable Name assigned to the Valuation Point. | [optional] 
**Properties** | [**Dictionary&lt;string, Property&gt;**](Property.md) | A set of properties for the diary entry. | [optional] 
**ApplyClearDown** | **bool?** | Defaults to null. Set to true if you want the closed period to have the clear down applied. | [optional] 
**UpdateInclusionDateNavAdjustments** | **bool?** | Defaults to null. Set to true if you have the required licence and want the InclusionDate property values to be used to determine whether items should be automatically included in the post close activities. | [optional] 
**PricingMethodologyOverride** | [**PricingMethodologyOverrideRequest**](PricingMethodologyOverrideRequest.md) |  | [optional] 
**BucketSetSeeds** | [**List&lt;BucketSetSeedRequest&gt;**](BucketSetSeedRequest.md) | Defaults to null. The closing balances to seed for bucket sets at this estimate valuation point, at most one per bucket set. They replace the seeds this variant of the valuation point had, and none removes them. Null leaves them as they are. While the valuation point is an estimate, each seeded bucket set&#39;s flow bucket values are its seed; finalising the valuation point stores them, and the next valuation point opens from them. A bucket set can only be seeded when the previous final valuation point has no values for it. The seed is trusted input: it is not reconciled to the share class NAVs. | [optional] 
**ApplyDeemedDisposals** | [**List&lt;DeemedDisposalSelection&gt;**](DeemedDisposalSelection.md) | Defaults to null. The deemed disposal definitions, each given by scope and code, that this valuation point applies when it is struck, in the order they run. They replace the definitions this variant of the valuation point applied, and none removes them. Null leaves them as they are. Each definition must exist and may be named once. Each may carry a mode, &#39;Recalculate&#39; or &#39;Fixed&#39;; one given without a mode is &#39;Recalculate&#39;. The selection cannot be changed once the valuation point is finalised. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string valuationPointCode = "valuationPointCode";
string variant = "example variant";
string name = "example name";
Dictionary<string, Property> properties = new Dictionary<string, Property>();
bool? applyClearDown = //"True";
bool? updateInclusionDateNavAdjustments = //"True";
PricingMethodologyOverrideRequest? pricingMethodologyOverride = new PricingMethodologyOverrideRequest();

List<BucketSetSeedRequest> bucketSetSeeds = new List<BucketSetSeedRequest>();
List<DeemedDisposalSelection> applyDeemedDisposals = new List<DeemedDisposalSelection>();

UpdateValuationPointRequest updateValuationPointRequestInstance = new UpdateValuationPointRequest(
    valuationPointCode: valuationPointCode,
    variant: variant,
    name: name,
    properties: properties,
    applyClearDown: applyClearDown,
    updateInclusionDateNavAdjustments: updateInclusionDateNavAdjustments,
    pricingMethodologyOverride: pricingMethodologyOverride,
    bucketSetSeeds: bucketSetSeeds,
    applyDeemedDisposals: applyDeemedDisposals);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.SetExternalDealingEstimatesCompletenessResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FundId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**DealingPoint** | **DateTimeOffset** | The dealing point the declaration is for: the exact date and time of the valuation point that reads the estimates. It can be declared before that valuation point exists. | [optional] 
**Complete** | **bool** | Whether the external dealing estimates at the dealing point are complete. False reopens a point that was complete. | [optional] 
**SourceSystem** | **string** | The one sending system whose set is declared, as if it had sent its set with that completeness. Leave it out to declare the whole dealing point, whatever systems loaded it: every share class is then complete, or not, and one with no estimates is complete with no flow. | [optional] 
**ShareClassCompleteness** | **Dictionary&lt;string, bool&gt;** | Whether the external dealing estimates of each share class of the fund are complete at the dealing point once the declaration is applied, keyed by the share class&#39;s LUSID instrument id. | [optional] 
**Links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId? fundId = new ResourceId();

bool complete = //"True";
string sourceSystem = "example sourceSystem";
Dictionary<string, bool> shareClassCompleteness = new Dictionary<string, bool>();
List<Link> links = new List<Link>();

SetExternalDealingEstimatesCompletenessResponse setExternalDealingEstimatesCompletenessResponseInstance = new SetExternalDealingEstimatesCompletenessResponse(
    fundId: fundId,
    dealingPoint: dealingPoint,
    complete: complete,
    sourceSystem: sourceSystem,
    shareClassCompleteness: shareClassCompleteness,
    links: links);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

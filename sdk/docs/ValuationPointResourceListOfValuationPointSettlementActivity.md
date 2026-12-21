# Lusid.Sdk.Model.ValuationPointResourceListOfValuationPointSettlementActivity
ResourceList with extra header fields used by the various ValuationPoint endpoints for returning additional context related to the list of results.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**StartValuationPoint** | [**DiaryEntry**](DiaryEntry.md) |  | [optional] 
**Diagnostics** | [**List&lt;ValuationPointDiagnostic&gt;**](ValuationPointDiagnostic.md) |  | [optional] 
**VarVersion** | [**ModelVersion**](ModelVersion.md) |  | 
**Values** | [**List&lt;ValuationPointSettlementActivity&gt;**](ValuationPointSettlementActivity.md) |  | 
**Href** | **string** |  | [optional] 
**NextPage** | **string** |  | [optional] 
**PreviousPage** | **string** |  | [optional] 
**Links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

DiaryEntry? startValuationPoint = new DiaryEntry();

List<ValuationPointDiagnostic> diagnostics = new List<ValuationPointDiagnostic>();
ModelVersion varVersion = new ModelVersion();
List<ValuationPointSettlementActivity> values = new List<ValuationPointSettlementActivity>();
string href = "example href";
string nextPage = "example nextPage";
string previousPage = "example previousPage";
List<Link> links = new List<Link>();

ValuationPointResourceListOfValuationPointSettlementActivity valuationPointResourceListOfValuationPointSettlementActivityInstance = new ValuationPointResourceListOfValuationPointSettlementActivity(
    startValuationPoint: startValuationPoint,
    diagnostics: diagnostics,
    varVersion: varVersion,
    values: values,
    href: href,
    nextPage: nextPage,
    previousPage: previousPage,
    links: links);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.TaxpayerScope
One taxpayer, and the options of the loss deferral rule that apply to it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Href** | **string** | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] 
**Id** | [**ResourceId**](ResourceId.md) |  | 
**DisplayName** | **string** | The name of the taxpayer. Filterable. | 
**Description** | **string** | A description of the taxpayer. Optional. Filterable. | [optional] 
**WindowDaysBefore** | **int** | The number of days before a loss sale in which an acquisition is a replacement, from 0 to 365. Defaults to 30 if not specified. | 
**WindowDaysAfter** | **int** | The number of days after a loss sale in which an acquisition is a replacement, from 0 to 365. Defaults to 30 if not specified. | 
**InScopeInstrumentTypes** | **List&lt;string&gt;** | The instrument types the loss deferral rule is applied to, for example &#39;Equity&#39;. Letters and digits only, at most 100 entries. An empty list leaves the choice to the defaults of the regime. | 
**ExceptionOnlyInstrumentTypes** | **List&lt;string&gt;** | The instrument types that are raised as an exception for review and never matched automatically. Letters and digits only, at most 100 entries. An instrument type cannot also be in inScopeInstrumentTypes. | 
**IncludeDigitalAssets** | **bool** | Whether the loss deferral rule is applied to spot digital assets. Defaults to false if not specified. | 
**TaxYearEnd** | [**TaxpayerScopeTaxYearEnd**](TaxpayerScopeTaxYearEnd.md) |  | 
**EquivalenceGroupDatasetId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**VarVersion** | [**ModelVersion**](ModelVersion.md) |  | [optional] 
**Links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string href = "example href";
ResourceId id = new ResourceId();
string displayName = "displayName";
string description = "example description";
List<string> inScopeInstrumentTypes = new List<string>();
List<string> exceptionOnlyInstrumentTypes = new List<string>();
bool includeDigitalAssets = //"True";
TaxpayerScopeTaxYearEnd taxYearEnd = new TaxpayerScopeTaxYearEnd();
ResourceId? equivalenceGroupDatasetId = new ResourceId();

ModelVersion? varVersion = new ModelVersion();

List<Link> links = new List<Link>();

TaxpayerScope taxpayerScopeInstance = new TaxpayerScope(
    href: href,
    id: id,
    displayName: displayName,
    description: description,
    windowDaysBefore: windowDaysBefore,
    windowDaysAfter: windowDaysAfter,
    inScopeInstrumentTypes: inScopeInstrumentTypes,
    exceptionOnlyInstrumentTypes: exceptionOnlyInstrumentTypes,
    includeDigitalAssets: includeDigitalAssets,
    taxYearEnd: taxYearEnd,
    equivalenceGroupDatasetId: equivalenceGroupDatasetId,
    varVersion: varVersion,
    links: links);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

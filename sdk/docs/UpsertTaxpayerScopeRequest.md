# Lusid.Sdk.Model.UpsertTaxpayerScopeRequest
The request used to create a Taxpayer Scope, or to replace all of its options from an effective datetime.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DisplayName** | **string** | The name of the taxpayer. Filterable. | 
**Description** | **string** | A description of the taxpayer. Optional. Filterable. | [optional] 
**WindowDaysBefore** | **int?** | The number of days before a loss sale in which an acquisition is a replacement, from 0 to 365. Defaults to 30 if not specified. | [optional] 
**WindowDaysAfter** | **int?** | The number of days after a loss sale in which an acquisition is a replacement, from 0 to 365. Defaults to 30 if not specified. | [optional] 
**InScopeInstrumentTypes** | **List&lt;string&gt;** | The instrument types the loss deferral rule is applied to, for example &#39;Equity&#39;. Letters and digits only, at most 100 entries. An empty list leaves the choice to the defaults of the regime. | [optional] 
**ExceptionOnlyInstrumentTypes** | **List&lt;string&gt;** | The instrument types that are raised as an exception for review and never matched automatically. Letters and digits only, at most 100 entries. An instrument type cannot also be in inScopeInstrumentTypes. | [optional] 
**IncludeDigitalAssets** | **bool?** | Whether the loss deferral rule is applied to spot digital assets. Defaults to false if not specified. | [optional] 
**TaxYearEnd** | [**TaxpayerScopeTaxYearEnd**](TaxpayerScopeTaxYearEnd.md) |  | [optional] 
**EquivalenceGroupDatasetId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**EffectiveAt** | **DateTimeOffset?** | The effective datetime from which the options apply. Defaults to the current LUSID system datetime if not specified. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string displayName = "displayName";
string description = "example description";
List<string> inScopeInstrumentTypes = new List<string>();
List<string> exceptionOnlyInstrumentTypes = new List<string>();
bool? includeDigitalAssets = //"True";
TaxpayerScopeTaxYearEnd? taxYearEnd = new TaxpayerScopeTaxYearEnd();

ResourceId? equivalenceGroupDatasetId = new ResourceId();


UpsertTaxpayerScopeRequest upsertTaxpayerScopeRequestInstance = new UpsertTaxpayerScopeRequest(
    displayName: displayName,
    description: description,
    windowDaysBefore: windowDaysBefore,
    windowDaysAfter: windowDaysAfter,
    inScopeInstrumentTypes: inScopeInstrumentTypes,
    exceptionOnlyInstrumentTypes: exceptionOnlyInstrumentTypes,
    includeDigitalAssets: includeDigitalAssets,
    taxYearEnd: taxYearEnd,
    equivalenceGroupDatasetId: equivalenceGroupDatasetId,
    effectiveAt: effectiveAt);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.WithholdingTaxDeMinimisCutOff

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RelationalDatasetDefinitionId** | [**ResourceId**](ResourceId.md) |  | 
**Fund** | [**ResourceId**](ResourceId.md) |  | [optional] 
**TaxMarket** | **string** | The tax market the cut-off applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every tax market. | [optional] 
**InstrumentType** | **string** | The instrument type the cut-off applies to: the LUSID instrument type of the instrument that paid the income. It is compared exactly and case-sensitively. Omitted for a cut-off that applies to every instrument type. | [optional] 
**EffectiveAt** | **DateTimeOffset** | The effective datetime from which the cut-off applies. | 
**CutOffAmount** | **decimal** | The cut-off amount, in the base currency of the claim&#39;s fund. A withholding tax reclaim claim is de minimis when its outstanding amount, in base currency at the trade-date rate, is at or below this amount. It must not be negative. At zero, no claim with an amount outstanding is de minimis. | 
**EffectiveAtEntered** | **string** | The effectiveAt datetime as entered when the DataPoint was created. | 
**DataPointVersion** | [**DataPointVersion**](DataPointVersion.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId relationalDatasetDefinitionId = new ResourceId();
ResourceId? fund = new ResourceId();

string taxMarket = "example taxMarket";
string instrumentType = "example instrumentType";decimal cutOffAmount = "cutOffAmount";

string effectiveAtEntered = "effectiveAtEntered";
DataPointVersion? dataPointVersion = new DataPointVersion();


WithholdingTaxDeMinimisCutOff withholdingTaxDeMinimisCutOffInstance = new WithholdingTaxDeMinimisCutOff(
    relationalDatasetDefinitionId: relationalDatasetDefinitionId,
    fund: fund,
    taxMarket: taxMarket,
    instrumentType: instrumentType,
    effectiveAt: effectiveAt,
    cutOffAmount: cutOffAmount,
    effectiveAtEntered: effectiveAtEntered,
    dataPointVersion: dataPointVersion);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.WithholdingTaxDeMinimisCutOff

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RelationalDatasetDefinitionId** | [**ResourceId**](ResourceId.md) |  | 
**Portfolio** | [**ResourceId**](ResourceId.md) |  | [optional] 
**TaxMarket** | **string** | The tax market the cut-off applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every tax market. | [optional] 
**InstrumentType** | **string** | The instrument type the cut-off applies to: your own class of the instrument that paid the income, the same value as in your withholding tax rate datasets. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every instrument type. | [optional] 
**EffectiveAt** | **DateTimeOffset** | The effective datetime from which the cut-off applies. | 
**CutOffAmount** | **decimal** | The cut-off amount, in the cut-off&#39;s base currency. A withholding tax reclaim claim is de minimis when its outstanding amount, in the base currency of its portfolio at the trade-date rate, is at or below this amount. It must not be negative. At zero, no claim with an amount outstanding is de minimis. | 
**EffectiveAtEntered** | **string** | The effectiveAt datetime as entered when the DataPoint was created. | 
**DataPointVersion** | [**DataPointVersion**](DataPointVersion.md) |  | [optional] 
**BaseCurrency** | **string** | The base currency of the portfolios the cut-off applies to, which is the currency of the cut-off amount. The cut-off applies only to a portfolio with this base currency, and its amount is never converted. It is compared exactly and case-sensitively. | 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId relationalDatasetDefinitionId = new ResourceId();
ResourceId? portfolio = new ResourceId();

string taxMarket = "example taxMarket";
string instrumentType = "example instrumentType";decimal cutOffAmount = "cutOffAmount";

string effectiveAtEntered = "effectiveAtEntered";
DataPointVersion? dataPointVersion = new DataPointVersion();

string baseCurrency = "baseCurrency";

WithholdingTaxDeMinimisCutOff withholdingTaxDeMinimisCutOffInstance = new WithholdingTaxDeMinimisCutOff(
    relationalDatasetDefinitionId: relationalDatasetDefinitionId,
    portfolio: portfolio,
    taxMarket: taxMarket,
    instrumentType: instrumentType,
    effectiveAt: effectiveAt,
    cutOffAmount: cutOffAmount,
    effectiveAtEntered: effectiveAtEntered,
    dataPointVersion: dataPointVersion,
    baseCurrency: baseCurrency);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

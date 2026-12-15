# Lusid.Sdk.Model.FundDefinitionRequest
The request used to create a Fund.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | **string** | The code given for the Fund. | 
**ShortCode** | **string** | A short code for the Fund. A fund structure tags journal entry lines with the short code of the member they originated from, so it should be unique across the funds of one structure. Optional. | [optional] 
**DisplayName** | **string** | The name of the Fund. | 
**Description** | **string** | A description for the Fund. | [optional] 
**BaseCurrency** | **string** | The base currency of the Fund in ISO 4217 currency code format. All portfolios must be of a matching base currency. | 
**InvestorStructure** | **string** | The Investor structure to be used by the Fund. Available values: NonUnitised, Classes. | [optional] 
**PortfolioIds** | [**List&lt;PortfolioEntityId&gt;**](PortfolioEntityId.md) | A list of the Portfolio IDs associated with the fund, which are part of the Fund. Note: These must all have the same base currency, which must also match the Fund Base Currency. | 
**FundConfigurationId** | [**ResourceId**](ResourceId.md) |  | 
**ShareClassInstrumentScopes** | **List&lt;string&gt;** | The scopes in which the instruments lie, currently limited to one. | [optional] 
**ShareClassInstruments** | [**List&lt;InstrumentResolutionDetail&gt;**](InstrumentResolutionDetail.md) | Details the user-provided instrument identifiers and the instrument resolved from them. These would be decommissioned in favour of the new AllocationGroups and ShareClasses structures. | [optional] 
**Type** | **string** | The kind of vehicle the fund is, one of the values of the system/fundVehicleType data type. Master and Feeder are deprecated: the structural role of a fund now lives on its fund structure node, and a fund with either type cannot be a member of a fund structure. Available values: Standalone, Master, Feeder, SPV, AIV, TaxBlocker, CarryVehicle, SponsorCommitmentVehicle, CoInvestVehicle, GPInterestHolder, SMA, CTA. | [optional] 
**TaxTransparency** | **string** | Whether the Fund is looked through for tax: Transparent passes its income and gains to its holders as their own, Opaque is taxed in its own right. Optional; if not set, a TaxBlocker is Opaque and a CarryVehicle or GPInterestHolder is Transparent. A fund structure requires it on every SPV and AIV member. Available values: Transparent, Opaque. | [optional] 
**InceptionDate** | **DateTimeOffset** | Inception date of the Fund | 
**DecimalPlaces** | **int?** | Number of decimal places for reporting | [optional] 
**ShareClassClosureTolerance** | **decimal?** | The largest residual NAV, as an absolute amount in the Fund&#39;s base currency, that a share class redeemed to zero units in issue has written off to the Fund automatically at the valuation point where it reaches zero units. The residual is compared after rounding to the base currency&#39;s minor unit, half away from zero, so a tolerance of zero still writes off a residual that rounds to nothing in that currency and keeps one of half a minor unit or more. A residual above the tolerance stays on the class and the valuation point carries a diagnostic. Cannot be negative. Optional; defaults to 10. | [optional] 
**PrimaryNavType** | [**NavTypeDefinition**](NavTypeDefinition.md) |  | 
**AdditionalNavTypes** | [**List&lt;NavTypeDefinition&gt;**](NavTypeDefinition.md) | The definitions for any additional NAVs on the Fund. | [optional] 
**Properties** | [**Dictionary&lt;string, Property&gt;**](Property.md) | A set of properties for the Fund. | [optional] 
**CreateInstrument** | **bool** | Whether to master an instrument upon fund creation. For unitised funds (Classes, Series, or Partners), an instrument is mastered per share class. A share class that supplies no ClientInternal identifier gets one of {FundScope}:{Code}:{ShareClassShortCode}. For non-unitised funds, a single instrument is mastered for the fund itself, with a ClientInternal identifier of {FundScope}:{Code}. Defaults to false. | [optional] 
**InstrumentScope** | **string** | The scope in which instruments are mastered when CreateInstrument is true. For non-unitised funds the fund scope also forms part of the fund instrument&#39;s ClientInternal identifier: {FundScope}:{Code}. Defaults to the default instrument scope. Legacy share class instruments are resolved via ShareClassInstrumentScopes instead. | [optional] 
**ShareClasses** | [**List&lt;ShareClassDefinition&gt;**](ShareClassDefinition.md) | An optional list of Share Class definitions for the Fund. | [optional] 
**PricingMethodology** | [**PricingMethodology**](PricingMethodology.md) |  | [optional] 
**ReportingPrices** | [**List&lt;ReportingPrice&gt;**](ReportingPrice.md) | Share class prices the Fund publishes at each valuation point under labels of its own, alongside the dealing price, for example a mid price for performance reporting. Optional. Each source other than Mid must be published by the valuation recipe of every active NAV type. Labels must be unique and cannot be dealingPrice, dealingBid or dealingOffer. Patch the list whole at /reportingPrices. | [optional] 
**DealingEstimates** | [**DealingEstimates**](DealingEstimates.md) |  | [optional] 
**WhtParameters** | [**WhtParameters**](WhtParameters.md) |  | [optional] 
**ValuationTemplateId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**PartnershipAccountingPortfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**TimeZoneConventions** | [**TimeZoneConventions**](TimeZoneConventions.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string code = "code";
string shortCode = "example shortCode";
string displayName = "displayName";
string description = "example description";
string baseCurrency = "baseCurrency";
string investorStructure = "example investorStructure";
List<PortfolioEntityId> portfolioIds = new List<PortfolioEntityId>();
ResourceId fundConfigurationId = new ResourceId();
List<string> shareClassInstrumentScopes = new List<string>();
List<InstrumentResolutionDetail> shareClassInstruments = new List<InstrumentResolutionDetail>();
string type = "example type";
string taxTransparency = "example taxTransparency";
NavTypeDefinition primaryNavType = new NavTypeDefinition();
List<NavTypeDefinition> additionalNavTypes = new List<NavTypeDefinition>();
Dictionary<string, Property> properties = new Dictionary<string, Property>();
bool createInstrument = //"True";
string instrumentScope = "example instrumentScope";
List<ShareClassDefinition> shareClasses = new List<ShareClassDefinition>();
PricingMethodology? pricingMethodology = new PricingMethodology();

List<ReportingPrice> reportingPrices = new List<ReportingPrice>();
DealingEstimates? dealingEstimates = new DealingEstimates();

WhtParameters? whtParameters = new WhtParameters();

ResourceId? valuationTemplateId = new ResourceId();

ResourceId? partnershipAccountingPortfolioId = new ResourceId();

TimeZoneConventions? timeZoneConventions = new TimeZoneConventions();


FundDefinitionRequest fundDefinitionRequestInstance = new FundDefinitionRequest(
    code: code,
    shortCode: shortCode,
    displayName: displayName,
    description: description,
    baseCurrency: baseCurrency,
    investorStructure: investorStructure,
    portfolioIds: portfolioIds,
    fundConfigurationId: fundConfigurationId,
    shareClassInstrumentScopes: shareClassInstrumentScopes,
    shareClassInstruments: shareClassInstruments,
    type: type,
    taxTransparency: taxTransparency,
    inceptionDate: inceptionDate,
    decimalPlaces: decimalPlaces,
    shareClassClosureTolerance: shareClassClosureTolerance,
    primaryNavType: primaryNavType,
    additionalNavTypes: additionalNavTypes,
    properties: properties,
    createInstrument: createInstrument,
    instrumentScope: instrumentScope,
    shareClasses: shareClasses,
    pricingMethodology: pricingMethodology,
    reportingPrices: reportingPrices,
    dealingEstimates: dealingEstimates,
    whtParameters: whtParameters,
    valuationTemplateId: valuationTemplateId,
    partnershipAccountingPortfolioId: partnershipAccountingPortfolioId,
    timeZoneConventions: timeZoneConventions);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

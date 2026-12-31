# Lusid.Sdk.Model.Portfolio
A portfolio of a particular type.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Href** | **string** | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] 
**Id** | [**ResourceId**](ResourceId.md) |  | 
**Type** | **string** | The type of the portfolio. Available values: Transaction, Reference, DerivedTransaction, SimplePosition, Composite. | 
**DisplayName** | **string** | The name of the portfolio. | 
**Description** | **string** | The long form description of the portfolio. | [optional] 
**Created** | **DateTimeOffset** | The effective datetime at which the portfolio was created. No transactions or constituents can be added to the portfolio before this date. | 
**EnablementDate** | **DateTimeOffset?** | The effective datetime from which instrument events and corporate actions are generated and applied to the portfolio. Transactions and holdings booked to the portfolio contribute to holdings, valuations and other computed results from its creation date whatever the enablement date. Defaults to the portfolio&#39;s creation date when not explicitly set. | [optional] 
**ParentPortfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**ParentPortfolioIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) | The scope and code of each portfolio this portfolio takes its contents from: the parent of a derived transaction portfolio, or the constituents of a composite portfolio at the effective date. Empty for a portfolio with no parent. | [optional] 
**VarVersion** | [**ModelVersion**](ModelVersion.md) |  | [optional] 
**StagedModifications** | [**StagedModificationsInfo**](StagedModificationsInfo.md) |  | [optional] 
**IsDerived** | **bool** | Whether or not this is a derived portfolio. | [optional] 
**BaseCurrency** | **string** | The base currency of the portfolio. | [optional] 
**Properties** | [**Dictionary&lt;string, Property&gt;**](Property.md) | The requested portfolio properties. These will be from the &#39;Portfolio&#39; domain. | [optional] 
**Relationships** | [**List&lt;Relationship&gt;**](Relationship.md) | A set of relationships associated to the portfolio. | [optional] 
**InstrumentScopes** | **List&lt;string&gt;** | The instrument scope resolution strategy of this portfolio. | [optional] 
**AccountingMethod** | **string** | The AccountingMethod used for the portfolio. Available values: Default, AverageCost, FirstInFirstOut, LastInFirstOut, HighestCostFirst, LowestCostFirst, ProRateByUnits, ProRateByCost, ProRateByCostPortfolioCurrency, IntraDayThenFirstInFirstOut, LongTermHighestCostFirst, LongTermHighestCostFirstPortfolioCurrency, HighestCostFirstPortfolioCurrency, LowestCostFirstPortfolioCurrency, MaximumLossMinimumGain, MaximumLossMinimumGainPortfolioCurrency. | [optional] 
**AmortisationMethod** | **string** | The amortisation method used by the portfolio for the calculation. Available values: NoAmortisation, StraightLine, EffectiveYield, StraightLineSettlementDate, EffectiveYieldSettlementDate. | [optional] 
**TransactionTypeScope** | **string** | The scope of the transaction types. | [optional] 
**CashGainLossCalculationDate** | **string** | The scope of the transaction types. | [optional] 
**InstrumentEventConfiguration** | [**InstrumentEventConfiguration**](InstrumentEventConfiguration.md) |  | [optional] 
**AmortisationRuleSetId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**TaxRuleSetScope** | **string** | The scope of the tax rule sets for this portfolio. | [optional] 
**SettlementConfiguration** | [**PortfolioSettlementConfiguration**](PortfolioSettlementConfiguration.md) |  | [optional] 
**TransactionExclusionFilter** | **string** | A filter expression that identifies transactions to exclude when building the transaction portfolio&#39;s transactions and holdings. Transactions matching this filter are flagged as excluded. | [optional] 
**TaxLotSelectionCostBasis** | **string** | The cost figure that cost-referencing accounting methods evaluate when selecting tax lots for a disposal. This can be: Cost or AmortisedCost. Defaults to Cost if not specified. Supply Default to explicitly reset it; a reset or never-configured basis reads back as absent. Available values: Default, Cost, AmortisedCost. | [optional] 
**FractionalUnitsTrueUpConfiguration** | [**FractionalUnitsTrueUpConfiguration**](FractionalUnitsTrueUpConfiguration.md) |  | [optional] 
**HoldingsFungibility** | **string** | Whether the portfolio&#39;s holdings are fungible across the currencies of a currency group. This can be: Default or Enabled. Defaults to Default if not specified, which currently means holdings fungibility is not applied. Supply Default to explicitly reset it; a reset or never-configured flag reads back as absent. Available values: Default, Enabled. | [optional] 
**ChargeableGainsRegime** | **string** | The chargeable gains regime the portfolio is elected into. This can be: Default or UkChargeableGains. Defaults to Default if not specified, which means no chargeable gains pooling is applied. Under UkChargeableGains, in-scope holdings (equities, preferred shares, fund share classes and simple instruments) are depleted under the UK chargeable gains rules regardless of the accounting method on the portfolio, transaction or custodian account; other holdings use the portfolio&#39;s accounting method. Supply Default to explicitly reset it; a reset or never-configured regime reads back as absent. Available values: Default, UkChargeableGains. | [optional] 
**LossDeferralRegime** | **string** | The loss deferral regime the portfolio is elected into. This can be: Default or UsWashSales. Defaults to Default if not specified, which means no loss deferral rule is applied. UsWashSales elects the portfolio into the US wash sale rule, which applies on top of the portfolio&#39;s accounting method. It requires a USD base currency and an accounting method other than AverageCost, cannot be combined with the UkChargeableGains chargeable gains regime, and is only available to domains that have been enabled for it. Supply Default to explicitly reset it; a reset or never-configured regime reads back as absent. Available values: Default, UsWashSales. | [optional] 
**AmortisationHorizon** | [**AmortisationHorizon**](AmortisationHorizon.md) |  | [optional] 
**AmortisationRecognitionSchedule** | [**AmortisationRecognitionSchedule**](AmortisationRecognitionSchedule.md) |  | [optional] 
**WhtParameters** | [**WhtParameters**](WhtParameters.md) |  | [optional] 
**TimeZoneConventions** | [**PortfolioTimeZoneConventions**](PortfolioTimeZoneConventions.md) |  | [optional] 
**Links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string href = "example href";
ResourceId id = new ResourceId();
string type = "type";
string displayName = "displayName";
string description = "example description";
ResourceId? parentPortfolioId = new ResourceId();

List<ResourceId> parentPortfolioIds = new List<ResourceId>();
ModelVersion? varVersion = new ModelVersion();

StagedModificationsInfo? stagedModifications = new StagedModificationsInfo();

bool isDerived = //"True";
string baseCurrency = "example baseCurrency";
Dictionary<string, Property> properties = new Dictionary<string, Property>();
List<Relationship> relationships = new List<Relationship>();
List<string> instrumentScopes = new List<string>();
string accountingMethod = "example accountingMethod";
string amortisationMethod = "example amortisationMethod";
string transactionTypeScope = "example transactionTypeScope";
string cashGainLossCalculationDate = "example cashGainLossCalculationDate";
InstrumentEventConfiguration? instrumentEventConfiguration = new InstrumentEventConfiguration();

ResourceId? amortisationRuleSetId = new ResourceId();

string taxRuleSetScope = "example taxRuleSetScope";
PortfolioSettlementConfiguration? settlementConfiguration = new PortfolioSettlementConfiguration();

string transactionExclusionFilter = "example transactionExclusionFilter";
string taxLotSelectionCostBasis = "example taxLotSelectionCostBasis";
FractionalUnitsTrueUpConfiguration? fractionalUnitsTrueUpConfiguration = new FractionalUnitsTrueUpConfiguration();

string holdingsFungibility = "example holdingsFungibility";
string chargeableGainsRegime = "example chargeableGainsRegime";
string lossDeferralRegime = "example lossDeferralRegime";
AmortisationHorizon? amortisationHorizon = new AmortisationHorizon();

AmortisationRecognitionSchedule? amortisationRecognitionSchedule = new AmortisationRecognitionSchedule();

WhtParameters? whtParameters = new WhtParameters();

PortfolioTimeZoneConventions? timeZoneConventions = new PortfolioTimeZoneConventions();

List<Link> links = new List<Link>();

Portfolio portfolioInstance = new Portfolio(
    href: href,
    id: id,
    type: type,
    displayName: displayName,
    description: description,
    created: created,
    enablementDate: enablementDate,
    parentPortfolioId: parentPortfolioId,
    parentPortfolioIds: parentPortfolioIds,
    varVersion: varVersion,
    stagedModifications: stagedModifications,
    isDerived: isDerived,
    baseCurrency: baseCurrency,
    properties: properties,
    relationships: relationships,
    instrumentScopes: instrumentScopes,
    accountingMethod: accountingMethod,
    amortisationMethod: amortisationMethod,
    transactionTypeScope: transactionTypeScope,
    cashGainLossCalculationDate: cashGainLossCalculationDate,
    instrumentEventConfiguration: instrumentEventConfiguration,
    amortisationRuleSetId: amortisationRuleSetId,
    taxRuleSetScope: taxRuleSetScope,
    settlementConfiguration: settlementConfiguration,
    transactionExclusionFilter: transactionExclusionFilter,
    taxLotSelectionCostBasis: taxLotSelectionCostBasis,
    fractionalUnitsTrueUpConfiguration: fractionalUnitsTrueUpConfiguration,
    holdingsFungibility: holdingsFungibility,
    chargeableGainsRegime: chargeableGainsRegime,
    lossDeferralRegime: lossDeferralRegime,
    amortisationHorizon: amortisationHorizon,
    amortisationRecognitionSchedule: amortisationRecognitionSchedule,
    whtParameters: whtParameters,
    timeZoneConventions: timeZoneConventions,
    links: links);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

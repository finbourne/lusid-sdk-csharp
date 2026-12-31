# Lusid.Sdk.Model.CreatePortfolioDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CorporateActionSourceId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**TaxLotSelectionCostBasis** | **string** | The cost figure that cost-referencing accounting methods evaluate when selecting tax lots for a disposal. This can be: Cost or AmortisedCost. If not supplied, the portfolio&#39;s current value is left unchanged; supply Default to reset it. A reset or never-configured basis reads back as absent. Available values: Default, Cost, AmortisedCost. | [optional] 
**FractionalUnitsTrueUpConfiguration** | [**FractionalUnitsTrueUpConfiguration**](FractionalUnitsTrueUpConfiguration.md) |  | [optional] 
**HoldingsFungibility** | **string** | Whether the portfolio&#39;s holdings are fungible across the currencies of a currency group. This can be: Default or Enabled. If not supplied, the portfolio&#39;s current value is left unchanged; supply Default to reset it. A reset or never-configured flag reads back as absent. Available values: Default, Enabled. | [optional] 
**ChargeableGainsRegime** | **string** | The chargeable gains regime the portfolio is elected into. This can be: Default or UkChargeableGains. If not supplied, the portfolio&#39;s current value is left unchanged; supply Default to reset it. A reset or never-configured regime reads back as absent. Available values: Default, UkChargeableGains. | [optional] 
**LossDeferralRegime** | **string** | The loss deferral regime the portfolio is elected into. This can be: Default or UsWashSales. If not supplied, the portfolio&#39;s current value is left unchanged; supply Default to reset it. A reset or never-configured regime reads back as absent. Available values: Default, UsWashSales. | [optional] 
**AmortisationHorizon** | [**AmortisationHorizon**](AmortisationHorizon.md) |  | [optional] 
**AmortisationRecognitionSchedule** | [**AmortisationRecognitionSchedule**](AmortisationRecognitionSchedule.md) |  | [optional] 
**WhtParameters** | [**WhtParameters**](WhtParameters.md) |  | [optional] 
**TimeZoneConventions** | [**PortfolioTimeZoneConventions**](PortfolioTimeZoneConventions.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId? corporateActionSourceId = new ResourceId();

string taxLotSelectionCostBasis = "example taxLotSelectionCostBasis";
FractionalUnitsTrueUpConfiguration? fractionalUnitsTrueUpConfiguration = new FractionalUnitsTrueUpConfiguration();

string holdingsFungibility = "example holdingsFungibility";
string chargeableGainsRegime = "example chargeableGainsRegime";
string lossDeferralRegime = "example lossDeferralRegime";
AmortisationHorizon? amortisationHorizon = new AmortisationHorizon();

AmortisationRecognitionSchedule? amortisationRecognitionSchedule = new AmortisationRecognitionSchedule();

WhtParameters? whtParameters = new WhtParameters();

PortfolioTimeZoneConventions? timeZoneConventions = new PortfolioTimeZoneConventions();


CreatePortfolioDetails createPortfolioDetailsInstance = new CreatePortfolioDetails(
    corporateActionSourceId: corporateActionSourceId,
    taxLotSelectionCostBasis: taxLotSelectionCostBasis,
    fractionalUnitsTrueUpConfiguration: fractionalUnitsTrueUpConfiguration,
    holdingsFungibility: holdingsFungibility,
    chargeableGainsRegime: chargeableGainsRegime,
    lossDeferralRegime: lossDeferralRegime,
    amortisationHorizon: amortisationHorizon,
    amortisationRecognitionSchedule: amortisationRecognitionSchedule,
    whtParameters: whtParameters,
    timeZoneConventions: timeZoneConventions);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

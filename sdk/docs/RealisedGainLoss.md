# Lusid.Sdk.Model.RealisedGainLoss

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstrumentScope** | **string** | The scope in which the instrument lies. | [optional] 
**InstrumentUid** | **string** | The unique Lusid Instrument Id (LUID) of the instrument that this gain or loss is associated with. | 
**Units** | **decimal** | The number of units of the associated instrument against which the gain or loss has been realised. | 
**PurchaseTradeDate** | **DateTimeOffset?** | The effective datetime at which the units associated with this gain or loss were originally purchased. | [optional] [readonly] 
**PurchaseSettlementDate** | **DateTimeOffset?** | The effective datetime at which the units associated with this gain or loss were originally settled. | [optional] [readonly] 
**PurchasePrice** | **decimal?** | The purchase price of each unit associated with this gain or loss. | [optional] 
**CostTradeCcy** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | 
**CostPortfolioCcy** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | 
**RealisedTradeCcy** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | 
**RealisedTotal** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | 
**RealisedMarket** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**RealisedCurrency** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**TaxLotId** | **string** | The identifier of the tax lot with which this gain or loss is associated. | [optional] 
**RealisedAmortisation** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**TradeDateToSettlementDateRealisedCurrency** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] 
**TransactionType** | **string** | The transaction type resolved for the allocation slice that realised this record, which can differ from the output transaction&#39;s type when a slice resolves against the opposite side of the book (for example a Buy whose slice covers a short). | [optional] 
**Properties** | [**Dictionary&lt;string, PerpetualProperty&gt;**](PerpetualProperty.md) | The sub-holding key properties of the holding this record was realised against, identifying the allocation slice it belongs to. | [optional] 
**ChargeableGains** | [**RealisedGainLossChargeableGains**](RealisedGainLossChargeableGains.md) |  | [optional] 
**Recognition** | [**RealisedGainLossRecognition**](RealisedGainLossRecognition.md) |  | [optional] 
**WashSale** | [**RealisedGainLossWashSale**](RealisedGainLossWashSale.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string instrumentScope = "example instrumentScope";
string instrumentUid = "instrumentUid";decimal units = "units";

CurrencyAndAmount costTradeCcy = new CurrencyAndAmount();
CurrencyAndAmount costPortfolioCcy = new CurrencyAndAmount();
CurrencyAndAmount realisedTradeCcy = new CurrencyAndAmount();
CurrencyAndAmount realisedTotal = new CurrencyAndAmount();
CurrencyAndAmount? realisedMarket = new CurrencyAndAmount();

CurrencyAndAmount? realisedCurrency = new CurrencyAndAmount();

string taxLotId = "example taxLotId";
CurrencyAndAmount? realisedAmortisation = new CurrencyAndAmount();

CurrencyAndAmount? tradeDateToSettlementDateRealisedCurrency = new CurrencyAndAmount();

string transactionType = "example transactionType";
Dictionary<string, PerpetualProperty> properties = new Dictionary<string, PerpetualProperty>();
RealisedGainLossChargeableGains? chargeableGains = new RealisedGainLossChargeableGains();

RealisedGainLossRecognition? recognition = new RealisedGainLossRecognition();

RealisedGainLossWashSale? washSale = new RealisedGainLossWashSale();


RealisedGainLoss realisedGainLossInstance = new RealisedGainLoss(
    instrumentScope: instrumentScope,
    instrumentUid: instrumentUid,
    units: units,
    purchaseTradeDate: purchaseTradeDate,
    purchaseSettlementDate: purchaseSettlementDate,
    purchasePrice: purchasePrice,
    costTradeCcy: costTradeCcy,
    costPortfolioCcy: costPortfolioCcy,
    realisedTradeCcy: realisedTradeCcy,
    realisedTotal: realisedTotal,
    realisedMarket: realisedMarket,
    realisedCurrency: realisedCurrency,
    taxLotId: taxLotId,
    realisedAmortisation: realisedAmortisation,
    tradeDateToSettlementDateRealisedCurrency: tradeDateToSettlementDateRealisedCurrency,
    transactionType: transactionType,
    properties: properties,
    chargeableGains: chargeableGains,
    recognition: recognition,
    washSale: washSale);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

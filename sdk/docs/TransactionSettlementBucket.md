# Lusid.Sdk.Model.TransactionSettlementBucket

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**SettlementCategory** | **string** | A category representing the set of movement types that this instruction applies to. Available values: StockSettlement, CashSettlement, DeferredCashReceipt. | 
**LusidInstrumentId** | **string** | The LusidInstrumentId of the instrument being settled. | 
**InstrumentScope** | **string** | The Scope of the instrument being settled. | 
**ContractualSettlementDate** | **DateTimeOffset?** | The contractual settlement date. Used to match the instruction to the correct settlement bucket. | [optional] 
**ContractedUnits** | **decimal** | The contracted units. | [optional] 
**SettledUnits** | **decimal** | The settled units. | [optional] 
**UnsettledUnits** | **decimal** | The unsettled units. | [optional] 
**OverdueUnits** | **decimal** | The overdue units. | [optional] 
**ConfiguredSettlement** | **string** | The effective method of settlement for the settlement bucket. This reflects any transaction-level settlement method overrides, falling back to the portfolio&#39;s SettlementConfiguration if no override applies. Available values: Automatic, Instructed, NotApplicable. | [optional] 
**Status** | **string** | The Status of the settlement bucket - &#39;Settled&#39;, &#39;Part Settled&#39; or &#39;Unsettled&#39;. Available values: Unsettled, PartSettled, Settled, None. | 
**SettlementInstructions** | [**List&lt;TransactionSettlementInstruction&gt;**](TransactionSettlementInstruction.md) | The settlement instructions received for this settlement bucket. | [optional] 
**Movements** | [**List&lt;TransactionSettlementMovement&gt;**](TransactionSettlementMovement.md) | The movements for the settlement bucket. | [optional] 
**CustodianAccountId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**ToleranceDifferenceUnits** | **decimal** | Where an instruction within the portfolio&#39;s settlement tolerance closed the bucket, the cash that moved less the amount owed: negative for a shortfall on a receivable, positive for a shortfall on a payable. Otherwise zero. | [optional] 
**ToleranceInForce** | [**SettlementToleranceInForce**](SettlementToleranceInForce.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string settlementCategory = "settlementCategory";
string lusidInstrumentId = "lusidInstrumentId";
string instrumentScope = "instrumentScope";decimal? contractedUnits = "example contractedUnits";decimal? settledUnits = "example settledUnits";decimal? unsettledUnits = "example unsettledUnits";decimal? overdueUnits = "example overdueUnits";
string configuredSettlement = "example configuredSettlement";
string status = "status";
List<TransactionSettlementInstruction> settlementInstructions = new List<TransactionSettlementInstruction>();
List<TransactionSettlementMovement> movements = new List<TransactionSettlementMovement>();
ResourceId? custodianAccountId = new ResourceId();
decimal? toleranceDifferenceUnits = "example toleranceDifferenceUnits";
SettlementToleranceInForce? toleranceInForce = new SettlementToleranceInForce();


TransactionSettlementBucket transactionSettlementBucketInstance = new TransactionSettlementBucket(
    settlementCategory: settlementCategory,
    lusidInstrumentId: lusidInstrumentId,
    instrumentScope: instrumentScope,
    contractualSettlementDate: contractualSettlementDate,
    contractedUnits: contractedUnits,
    settledUnits: settledUnits,
    unsettledUnits: unsettledUnits,
    overdueUnits: overdueUnits,
    configuredSettlement: configuredSettlement,
    status: status,
    settlementInstructions: settlementInstructions,
    movements: movements,
    custodianAccountId: custodianAccountId,
    toleranceDifferenceUnits: toleranceDifferenceUnits,
    toleranceInForce: toleranceInForce);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

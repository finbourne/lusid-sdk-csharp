# Lusid.Sdk.Model.SettlementInstructionRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**SettlementInstructionId** | **string** |  | 
**TransactionId** | **string** |  | 
**SettlementCategory** | **string** | Available values: StockSettlement, CashSettlement, DeferredCashReceipt. | 
**InstructionType** | **string** | Available values: Complete, CancelAutomatic, Partial. | [optional] 
**InstrumentIdentifiers** | **Dictionary&lt;string, string&gt;** |  | 
**ContractualSettlementDate** | **DateTimeOffset?** |  | [optional] 
**ActualSettlementDate** | **DateTimeOffset** |  | 
**Units** | **decimal** |  | 
**SubHoldingKeyOverrides** | [**Dictionary&lt;string, PerpetualProperty&gt;**](PerpetualProperty.md) |  | [optional] 
**CustodianAccountOverride** | [**ResourceId**](ResourceId.md) |  | [optional] 
**InstructionToPortfolioRate** | **decimal?** |  | [optional] 
**SettlementInLieu** | [**SettlementInLieu**](SettlementInLieu.md) |  | [optional] 
**Properties** | [**List&lt;PerpetualProperty&gt;**](PerpetualProperty.md) |  | [optional] 
**ApplyTolerance** | **bool?** |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string settlementInstructionId = "settlementInstructionId";
string transactionId = "transactionId";
string settlementCategory = "settlementCategory";
string instructionType = "example instructionType";
Dictionary<string, string> instrumentIdentifiers = new Dictionary<string, string>();decimal units = "units";

Dictionary<string, PerpetualProperty> subHoldingKeyOverrides = new Dictionary<string, PerpetualProperty>();
ResourceId? custodianAccountOverride = new ResourceId();

SettlementInLieu? settlementInLieu = new SettlementInLieu();

List<PerpetualProperty> properties = new List<PerpetualProperty>();
bool? applyTolerance = //"True";

SettlementInstructionRequest settlementInstructionRequestInstance = new SettlementInstructionRequest(
    settlementInstructionId: settlementInstructionId,
    transactionId: transactionId,
    settlementCategory: settlementCategory,
    instructionType: instructionType,
    instrumentIdentifiers: instrumentIdentifiers,
    contractualSettlementDate: contractualSettlementDate,
    actualSettlementDate: actualSettlementDate,
    units: units,
    subHoldingKeyOverrides: subHoldingKeyOverrides,
    custodianAccountOverride: custodianAccountOverride,
    instructionToPortfolioRate: instructionToPortfolioRate,
    settlementInLieu: settlementInLieu,
    properties: properties,
    applyTolerance: applyTolerance);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.SettlementInstructionRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**SettlementInstructionId** | **string** | The instruction identifier. Unique within the portfolio. | 
**TransactionId** | **string** | The ID for the transaction being instructed. | 
**SettlementCategory** | **string** | A category representing the set of movement types that this instruction applies to. Available values: StockSettlement, CashSettlement, DeferredCashReceipt. | 
**InstructionType** | **string** | The type of instruction which can be Complete or CancelAutomatic. Complete means that the instruction is intended to completely settle a settlement bucket. CancelAutomatic means that it is intended to cancel Automatic settlement. Available values: Complete, CancelAutomatic, Partial. | [optional] 
**InstrumentIdentifiers** | **Dictionary&lt;string, string&gt;** | A set of instrument identifiers that can resolve the settlement instruction to a unique instrument. | 
**ContractualSettlementDate** | **DateTimeOffset?** | The contractual settlement date. Used to match the instruction to the correct settlement bucket. Required when the portfolio&#39;s settlement method for the instruction&#39;s settlement category is Automatic, or when that category has an override settlement method, whatever value the override returns and whatever the transaction type. An instruction without the date is then refused. The date can be left out only when the settlement method for the category is Instructed and the category has no override settlement method. An instruction of type CancelAutomatic always needs the date, and it must equal the actual settlement date. A date that differs from the transaction&#39;s settlement date is accepted, but the instruction then does not match the settlement bucket and does not settle it. | [optional] 
**ActualSettlementDate** | **DateTimeOffset** | The date that settlement takes place. | 
**Units** | **decimal** | The number of units for the instruction. | 
**SubHoldingKeyOverrides** | [**Dictionary&lt;string, PerpetualProperty&gt;**](PerpetualProperty.md) | Allows one or more sub-holding keys to be overridden for any movement being settled by an instruction. Providing a key and value will set the sub-holding key to the specified value; Providing a key only will nullify the sub-holding key. Not referenced sub-holding keys will not be impacted.  | [optional] 
**CustodianAccountOverride** | [**ResourceId**](ResourceId.md) |  | [optional] 
**InstructionToPortfolioRate** | **decimal?** | The exchange rate between the Settlement Instruction and Portfolio. | [optional] 
**SettlementInLieu** | [**SettlementInLieu**](SettlementInLieu.md) |  | [optional] 
**Properties** | [**List&lt;PerpetualProperty&gt;**](PerpetualProperty.md) | A list of unique settlement instruction properties and associated values to store for the instruction. Each property must be from the &#39;SettlementInstruction&#39; domain. | [optional] 
**ApplyTolerance** | **bool?** | Whether the portfolio&#39;s settlement tolerance may be applied to this instruction. If not provided, a new instruction defaults to true and an existing instruction keeps its current value. | [optional] 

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

# Lusid.Sdk.Model.TransactionSettlementInstruction

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**SettlementInstructionId** | **string** | The instruction identifier. Unique within the portfolio. | 
**InstructionType** | **string** | The type of instruction which can be Complete or CancelAutomatic. Complete means that the instruction is intended to completely settle a settlement bucket. CancelAutomatic means that it is intended to cancel Automatic settlement. Available values: Complete, CancelAutomatic, Partial. | 
**ActualSettlementDate** | **DateTimeOffset** | The date that settlement takes place. | 
**Units** | **decimal** | The number of units for the instruction. | 
**TransactionId** | **string** | The ID for the transaction being instructed. | 
**SettlementCategory** | **string** | A category representing the set of movement types that this instruction applies to. Available values: StockSettlement, CashSettlement, DeferredCashReceipt, NotApplicable. | 
**LusidInstrumentId** | **string** | The LusidInstrumentId of the instrument being settled. | 
**ContractualSettlementDate** | **DateTimeOffset?** | The contractual settlement date. Used to match the instruction to the correct settlement bucket. | [optional] 
**SubHoldingKeyOverrides** | [**Dictionary&lt;string, PerpetualProperty&gt;**](PerpetualProperty.md) | Allows one or more sub-holding keys to be overridden for any movement being settled by an instruction. Providing a key and value will set the sub-holding key to the specified value; Providing a key only will nullify the sub-holding key. Not referenced sub-holding keys will not be impacted.  | [optional] 
**CustodianAccountOverride** | [**ResourceId**](ResourceId.md) |  | [optional] 
**InstrumentIdentifiers** | **Dictionary&lt;string, string&gt;** | A set of instrument identifiers that can resolve the settlement instruction to a unique instrument. | 
**Status** | **string** | The status of the settlement instruction. Available values: Applied, Inactive, Invalid, Orphan, Rejected. Available values: Invalid, Rejected, Applied, Orphan. | [optional] 
**InstructionToPortfolioRate** | **decimal?** | The exchange rate between the Settlement Instruction and Portfolio. | [optional] 
**SettlementInLieu** | [**SettlementInLieu**](SettlementInLieu.md) |  | [optional] 
**IsActive** | **bool** | Indicates whether the settlement instruction is active. When false, the instruction has no impact on settlement positions, but remains visible. Defaults to true. | [optional] 
**Properties** | [**Dictionary&lt;string, PerpetualProperty&gt;**](PerpetualProperty.md) | The properties which have been requested to be decorated onto the settlement instruction. These will be from the &#39;SettlementInstruction&#39;, &#39;Portfolio&#39;, or &#39;Instrument&#39; domains. | [optional] 
**VarVersion** | [**ModelVersion**](ModelVersion.md) |  | [optional] 
**ProblemCode** | **string** | Why the settlement instruction was not applied. Set only when the status is Invalid, Orphan or Rejected. | [optional] 
**ApplyTolerance** | **bool** | Whether the portfolio&#39;s settlement tolerance may be applied to this instruction. Defaults to true. | [optional] 
**ToleranceOutcome** | [**SettlementToleranceOutcome**](SettlementToleranceOutcome.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string settlementInstructionId = "settlementInstructionId";
string instructionType = "instructionType";decimal units = "units";

string transactionId = "transactionId";
string settlementCategory = "settlementCategory";
string lusidInstrumentId = "lusidInstrumentId";
Dictionary<string, PerpetualProperty> subHoldingKeyOverrides = new Dictionary<string, PerpetualProperty>();
ResourceId? custodianAccountOverride = new ResourceId();

Dictionary<string, string> instrumentIdentifiers = new Dictionary<string, string>();
string status = "example status";
SettlementInLieu? settlementInLieu = new SettlementInLieu();

bool isActive = //"True";
Dictionary<string, PerpetualProperty> properties = new Dictionary<string, PerpetualProperty>();
ModelVersion? varVersion = new ModelVersion();

string problemCode = "example problemCode";
bool applyTolerance = //"True";
SettlementToleranceOutcome? toleranceOutcome = new SettlementToleranceOutcome();


TransactionSettlementInstruction transactionSettlementInstructionInstance = new TransactionSettlementInstruction(
    settlementInstructionId: settlementInstructionId,
    instructionType: instructionType,
    actualSettlementDate: actualSettlementDate,
    units: units,
    transactionId: transactionId,
    settlementCategory: settlementCategory,
    lusidInstrumentId: lusidInstrumentId,
    contractualSettlementDate: contractualSettlementDate,
    subHoldingKeyOverrides: subHoldingKeyOverrides,
    custodianAccountOverride: custodianAccountOverride,
    instrumentIdentifiers: instrumentIdentifiers,
    status: status,
    instructionToPortfolioRate: instructionToPortfolioRate,
    settlementInLieu: settlementInLieu,
    isActive: isActive,
    properties: properties,
    varVersion: varVersion,
    problemCode: problemCode,
    applyTolerance: applyTolerance,
    toleranceOutcome: toleranceOutcome);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.ValuationPointSettlementActivity

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**JournalEntryAction** | **string** | Default for activity settled in the period. Reversal and TrueUp for the correction of activity dated in a period accepted before it: what was reported and is no longer so, and what replaced it. Available values: Default, Reversal, TrueUp. | 
**AccountingDate** | **DateTimeOffset** | The activity date of a Default row. The start of the period a Reversal or TrueUp row is reported in. | 
**OriginalValuationPointCode** | **string** | The valuation point whose period contains the activity date of a Reversal or TrueUp row. Not populated for a Default row. | [optional] 
**CorrectionReason** | **string** | Why a Reversal or TrueUp row is reported: TransactionBackdated, TransactionAmended, TransactionCancelled, InstructionAdded, InstructionAmended, InstructionCancelled, InstructionRejected, AutomaticCancelled, EventAdded, EventAmended, EventCancelled or EntitlementChanged. EventAdded is an event that did not exist when the period was accepted, and EventAmended one that did and has changed since. Not populated for a Default row. Available values: TransactionBackdated, TransactionAmended, TransactionCancelled, InstructionAdded, InstructionAmended, InstructionCancelled, InstructionRejected, AutomaticCancelled, EventAmended, EventCancelled, EntitlementChanged, EventAdded. | [optional] 
**SettlementCurrency** | **string** | The ISO code of the currency the cash settled in. For a settlement in lieu this is the currency paid. | [optional] 
**PortfolioId** | [**ResourceId**](ResourceId.md) |  | 
**SettlementActivity** | [**SettlementActivity**](SettlementActivity.md) |  | 
**Properties** | [**Dictionary&lt;string, Property&gt;**](Property.md) | The requested properties of the instrument the activity settles, and of its portfolio. Not populated when none are asked for. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string journalEntryAction = "journalEntryAction";
string originalValuationPointCode = "example originalValuationPointCode";
string correctionReason = "example correctionReason";
string settlementCurrency = "example settlementCurrency";
ResourceId portfolioId = new ResourceId();
SettlementActivity settlementActivity = new SettlementActivity();
Dictionary<string, Property> properties = new Dictionary<string, Property>();

ValuationPointSettlementActivity valuationPointSettlementActivityInstance = new ValuationPointSettlementActivity(
    journalEntryAction: journalEntryAction,
    accountingDate: accountingDate,
    originalValuationPointCode: originalValuationPointCode,
    correctionReason: correctionReason,
    settlementCurrency: settlementCurrency,
    portfolioId: portfolioId,
    settlementActivity: settlementActivity,
    properties: properties);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

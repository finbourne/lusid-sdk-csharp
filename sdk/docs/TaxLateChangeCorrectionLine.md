# Lusid.Sdk.Model.TaxLateChangeCorrectionLine

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TransactionId** | **string** | The identifier of the transaction, or other source, the lines were posted for. | 
**JournalEntryAction** | **string** | Whether the lines reverse what the ledger held or post it again. Available values: Reversal, TrueUp. | 
**AccountingDate** | **DateTimeOffset** | The earliest date the lines are accounted for on. | 
**ActivityDate** | **DateTimeOffset** | The earliest date of the activity the lines correct. | 
**InstrumentId** | **string** | The LUSID unique identifier of the lines&#39; instrument: the security&#39;s, where the lines are on a security and on the cash it settles in. | [optional] 
**EconomicBucket** | **string** | The economic bucket of the lines. | 
**BaseAmount** | **decimal** | The sum of the lines in the base currency of the Fund, signed as the ledger signs them: a debit is positive. | 

```csharp
using Lusid.Sdk.Model;
using System;

string transactionId = "transactionId";
string journalEntryAction = "journalEntryAction";
string instrumentId = "example instrumentId";
string economicBucket = "economicBucket";decimal baseAmount = "baseAmount";


TaxLateChangeCorrectionLine taxLateChangeCorrectionLineInstance = new TaxLateChangeCorrectionLine(
    transactionId: transactionId,
    journalEntryAction: journalEntryAction,
    accountingDate: accountingDate,
    activityDate: activityDate,
    instrumentId: instrumentId,
    economicBucket: economicBucket,
    baseAmount: baseAmount);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

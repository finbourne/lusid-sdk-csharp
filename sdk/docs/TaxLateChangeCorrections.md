# Lusid.Sdk.Model.TaxLateChangeCorrections

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**From** | **DateTimeOffset** | The start of the tax period, which the ledger was read from. | 
**To** | **DateTimeOffset** | The datetime the ledger was read to: the time of the request. | 
**ReversalTotal** | **decimal** | The capital gain or loss the reversal lines take out of the ledger: the sum of the reversal lines in the realised and unrealised gain and loss buckets, with a gain positive. | 
**TrueUpTotal** | **decimal** | The capital gain or loss the true-up lines put into the ledger, with a gain positive. | 
**NetTotal** | **decimal** | The sum of reversalTotal and trueUpTotal. | 
**LineCount** | **int** | The number of correction rows, however many are listed. | 
**Lines** | [**List&lt;TaxLateChangeCorrectionLine&gt;**](TaxLateChangeCorrectionLine.md) | The correction lines summed to one row for each transaction, action and economic bucket, ordered by those. At most 500 are listed. | 

```csharp
using Lusid.Sdk.Model;
using System;
decimal reversalTotal = "reversalTotal";
decimal trueUpTotal = "trueUpTotal";
decimal netTotal = "netTotal";

List<TaxLateChangeCorrectionLine> lines = new List<TaxLateChangeCorrectionLine>();

TaxLateChangeCorrections taxLateChangeCorrectionsInstance = new TaxLateChangeCorrections(
    from: from,
    to: to,
    reversalTotal: reversalTotal,
    trueUpTotal: trueUpTotal,
    netTotal: netTotal,
    lineCount: lineCount,
    lines: lines);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

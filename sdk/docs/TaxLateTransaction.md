# Lusid.Sdk.Model.TaxLateTransaction

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Portfolio** | [**ResourceId**](ResourceId.md) |  | 
**TransactionId** | **string** | The identifier of the transaction. | 
**ChangeType** | **string** | What was done to the transaction. Available values: TransactionAdded, TransactionAmended, TransactionCancelled. | 
**InstrumentId** | **string** | The LUSID unique identifier of the transaction&#39;s instrument. | 
**InstrumentName** | **string** | The name of the transaction&#39;s instrument. | [optional] 
**TransactionType** | **string** | The type of the transaction. | 
**TradeDate** | **DateTimeOffset** | The trade date of the transaction. | 
**SettlementDate** | **DateTimeOffset** | The settlement date of the transaction. | 
**EnteredAt** | **DateTimeOffset?** | The asAt the change was made at. Absent where the records do not carry it. | [optional] 
**UserId** | **string** | The user who made the change. Absent where the records do not carry it. | [optional] 
**InPeriod** | **bool** | Whether the trade date is inside the tax period. A transaction dated before the period is listed as well, because it changes what the period opens with. | 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId portfolio = new ResourceId();
string transactionId = "transactionId";
string changeType = "changeType";
string instrumentId = "instrumentId";
string instrumentName = "example instrumentName";
string transactionType = "transactionType";
string userId = "example userId";
bool inPeriod = //"True";

TaxLateTransaction taxLateTransactionInstance = new TaxLateTransaction(
    portfolio: portfolio,
    transactionId: transactionId,
    changeType: changeType,
    instrumentId: instrumentId,
    instrumentName: instrumentName,
    transactionType: transactionType,
    tradeDate: tradeDate,
    settlementDate: settlementDate,
    enteredAt: enteredAt,
    userId: userId,
    inPeriod: inPeriod);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

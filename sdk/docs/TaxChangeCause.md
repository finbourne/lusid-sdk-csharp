# Lusid.Sdk.Model.TaxChangeCause

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | The kind of change. Available values: TransactionAdded, TransactionAmended, TransactionCancelled, InstrumentEvent, Price, Classification, Override, ConfigurationVersion, Acknowledgement. Price and ConfigurationVersion are never produced, and further values may be added. | 
**Id** | **string** | The identifier of the change: the transaction id for a transaction cause, the instrument event id for an InstrumentEvent, instrument:property for a Classification or an Override, and the row&#39;s itemId for an Acknowledgement. | 
**Description** | **string** | A description of the change. The reason given, for an Acknowledgement. | 
**Portfolio** | [**ResourceId**](ResourceId.md) |  | [optional] 
**UserId** | **string** | The user who made the change. Absent where the records do not carry it. | [optional] 
**AsAt** | **DateTimeOffset?** | The asAt the change was made at. Absent where the records do not carry it. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string type = "type";
string id = "id";
string description = "description";
ResourceId? portfolio = new ResourceId();

string userId = "example userId";

TaxChangeCause taxChangeCauseInstance = new TaxChangeCause(
    type: type,
    id: id,
    description: description,
    portfolio: portfolio,
    userId: userId,
    asAt: asAt);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

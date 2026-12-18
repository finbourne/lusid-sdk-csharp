# Lusid.Sdk.Model.TaxTakeOnCheckRecordRow
One record behind a side of a take-on reconciliation check.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Side** | **string** | Expected for a record of the take-on as loaded, Actual for a LUSID record. | [optional] 
**RecordType** | **string** | The kind of record: LoadedTaxLot, LoadedAddition, Transaction, TaxLot, Addition or Holding. | [optional] 
**RecordId** | **string** | The identifier of the record: a loaded lot or addition, a transaction id or a tax lot id. | [optional] 
**FundId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**PortfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**InstrumentId** | **string** | The LUSID unique identifier of the instrument. Absent on a fund-level row. | [optional] 
**PoolRole** | **string** | The chargeable gains role of the pool record: Section104Pool, Holding1982 or Holding1965. Absent on a holding-level row. | [optional] 
**Date** | **DateTimeOffset?** | The date of the record: the purchase date of a lot, the date of an addition or the date of a transaction. | [optional] 
**Units** | **decimal?** | The units of the record, where it carries units. | [optional] 
**Amount** | **decimal?** | The amount of the record in the figure the check compares, where it carries one. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string side = "example side";
string recordType = "example recordType";
string recordId = "example recordId";
ResourceId? fundId = new ResourceId();

ResourceId? portfolioId = new ResourceId();

string instrumentId = "example instrumentId";
string poolRole = "example poolRole";

TaxTakeOnCheckRecordRow taxTakeOnCheckRecordRowInstance = new TaxTakeOnCheckRecordRow(
    side: side,
    recordType: recordType,
    recordId: recordId,
    fundId: fundId,
    portfolioId: portfolioId,
    instrumentId: instrumentId,
    poolRole: poolRole,
    date: date,
    units: units,
    amount: amount);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

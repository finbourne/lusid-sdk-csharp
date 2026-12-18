# Lusid.Sdk.Model.TaxTakeOnLoadedRecord
One record of a chargeable gains take-on as it was loaded: a tax lot, or an addition to a 1982 holding.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RecordId** | **string** | The identifier of the loaded record, unique within a response. | [optional] 
**RecordType** | **string** | LoadedTaxLot for a tax lot of the take-on, LoadedAddition for an addition to a 1982 holding. | [optional] 
**FundId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**PortfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**InstrumentId** | **string** | The LUSID unique identifier of the instrument. Absent on a fund-level row. | [optional] 
**PoolRole** | **string** | The chargeable gains role of the pool record: Section104Pool, Holding1982 or Holding1965. Absent on a holding-level row. | [optional] 
**LoadedEffectiveAt** | **DateTimeOffset** | The effective datetime the record was loaded at. | [optional] 
**LoadedAsAt** | **DateTimeOffset** | The asAt the record was loaded at. | [optional] 
**Date** | **DateTimeOffset?** | The purchase date of a loaded lot, or the date of an addition. | [optional] 
**Units** | **decimal?** | The units of a loaded lot. Absent on an addition. | [optional] 
**Cost** | **decimal?** | The cost of a loaded lot in the portfolio&#39;s base currency, or the cost of an addition. | [optional] 
**Indexation** | **decimal?** | The indexation allowance loaded with the record. Absent when none was loaded. | [optional] 
**IndexedTo** | **DateTimeOffset?** | The date the loaded indexation runs to. Absent when none was loaded. | [optional] 
**OriginalCost** | **decimal?** | The original cost of a 1982 or 1965 holding. Absent when none was loaded. | [optional] 
**MarketValue1982** | **decimal?** | The 31 March 1982 market value of a 1982 or 1965 holding. Absent when none was loaded. | [optional] 
**RebasingElection** | **bool?** | Whether a rebasing election was loaded with the record. Absent when none was loaded. | [optional] 
**PaidCost** | **decimal?** | The cost paid for an addition, where it differs from its cost. Absent when none was loaded. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string recordId = "example recordId";
string recordType = "example recordType";
ResourceId? fundId = new ResourceId();

ResourceId? portfolioId = new ResourceId();

string instrumentId = "example instrumentId";
string poolRole = "example poolRole";
bool? rebasingElection = //"True";

TaxTakeOnLoadedRecord taxTakeOnLoadedRecordInstance = new TaxTakeOnLoadedRecord(
    recordId: recordId,
    recordType: recordType,
    fundId: fundId,
    portfolioId: portfolioId,
    instrumentId: instrumentId,
    poolRole: poolRole,
    loadedEffectiveAt: loadedEffectiveAt,
    loadedAsAt: loadedAsAt,
    date: date,
    units: units,
    cost: cost,
    indexation: indexation,
    indexedTo: indexedTo,
    originalCost: originalCost,
    marketValue1982: marketValue1982,
    rebasingElection: rebasingElection,
    paidCost: paidCost);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

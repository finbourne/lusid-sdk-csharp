# Lusid.Sdk.Model.TaxTakeOnCheckResponse
One check of a take-on reconciliation with the records behind each of its sides.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CheckId** | **string** | The identifier of the check, stable across reads of the same take-on. Pass it to GetTaxTakeOnReconciliationCheck to see the records behind the row. | [optional] 
**CheckCode** | **string** | The kind of check: HoldingPosition, NominalRollForward, PoolUnits, PoolRecordUnits, PoolRecordCost, PoolRecordIndexedCost, PoolRecordIndexedTo, Holding1982OriginalCost, Holding1982MarketValue, AdditionCost or AdditionIndexation. BroughtForwardVintage, BroughtForwardLosses and LoanRelationshipCarryingValue are reserved for checks against the prior return and are not produced yet. | [optional] 
**Level** | **string** | What the row compares: Holding, Pool, PoolRecord or Addition. Fund is reserved for a figure of the fund as a whole and is not produced yet. | [optional] 
**FundId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**PortfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**InstrumentId** | **string** | The LUSID unique identifier of the instrument. Absent on a fund-level row. | [optional] 
**PoolRole** | **string** | The chargeable gains role of the pool record: Section104Pool, Holding1982 or Holding1965. Absent on a holding-level row. | [optional] 
**RecordId** | **string** | The identifier of the record within the holding, for example the date of a 1982 holding addition. Absent when the row covers the whole holding or pool record. | [optional] 
**ComparedAt** | **DateTimeOffset** | The effective datetime the two sides are compared at: the datetime the take-on was loaded at, or the take-on date for a check that rolls the loaded position forward. | [optional] 
**Expected** | **decimal?** | The figure from the take-on as loaded. A cost or an indexed cost is the sum of the loaded lots with each lot rounded to the base currency of its portfolio as the take-on booked it. Absent on a check that compares dates. | [optional] 
**Actual** | **decimal?** | The figure LUSID holds. Absent on a check that compares dates. | [optional] 
**Difference** | **decimal?** | Actual less expected. Absent on a check that compares dates. | [optional] 
**Tolerance** | **decimal** | The largest absolute difference that still passes: zero for units, 0.005 for amounts so that they agree to the penny. | [optional] 
**ExpectedDate** | **DateTimeOffset?** | The date from the take-on as loaded, on a check that compares dates. | [optional] 
**ActualDate** | **DateTimeOffset?** | The date LUSID holds, on a check that compares dates. | [optional] 
**Status** | **string** | Pass, Fail or NotApplicable. | [optional] 
**Message** | **string** | A description of what was compared and, on a failing check, of the break. | [optional] 
**ExpectedRecords** | [**List&lt;TaxTakeOnCheckRecordRow&gt;**](TaxTakeOnCheckRecordRow.md) | The records of the take-on as loaded that make up the expected figure. | [optional] 
**ActualRecords** | [**List&lt;TaxTakeOnCheckRecordRow&gt;**](TaxTakeOnCheckRecordRow.md) | The LUSID records that make up the actual figure. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string checkId = "example checkId";
string checkCode = "example checkCode";
string level = "example level";
ResourceId? fundId = new ResourceId();

ResourceId? portfolioId = new ResourceId();

string instrumentId = "example instrumentId";
string poolRole = "example poolRole";
string recordId = "example recordId";decimal? tolerance = "example tolerance";
string status = "example status";
string message = "example message";
List<TaxTakeOnCheckRecordRow> expectedRecords = new List<TaxTakeOnCheckRecordRow>();
List<TaxTakeOnCheckRecordRow> actualRecords = new List<TaxTakeOnCheckRecordRow>();

TaxTakeOnCheckResponse taxTakeOnCheckResponseInstance = new TaxTakeOnCheckResponse(
    checkId: checkId,
    checkCode: checkCode,
    level: level,
    fundId: fundId,
    portfolioId: portfolioId,
    instrumentId: instrumentId,
    poolRole: poolRole,
    recordId: recordId,
    comparedAt: comparedAt,
    expected: expected,
    actual: actual,
    difference: difference,
    tolerance: tolerance,
    expectedDate: expectedDate,
    actualDate: actualDate,
    status: status,
    message: message,
    expectedRecords: expectedRecords,
    actualRecords: actualRecords);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

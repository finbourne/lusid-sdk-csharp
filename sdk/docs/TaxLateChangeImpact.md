# Lusid.Sdk.Model.TaxLateChangeImpact

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TaxPeriod** | [**TaxAccountingPeriod**](TaxAccountingPeriod.md) |  | 
**ReturnStatus** | **string** | The status of the period&#39;s tax return at asAt. A return has late changes only once it is Final. Available values: Draft, Prepared, Reviewed, SignedOff, Final. | 
**FinalAsAt** | **DateTimeOffset?** | The asAt the return went Final, which the tax records are compared from. Absent when the return is not Final, in which case nothing is compared. | [optional] 
**AsAt** | **DateTimeOffset** | The asAt the tax records as they stand were read at. | 
**HasLateChanges** | **bool** | Whether any item of the tax records changed, or any transaction or instrument event that can reach them was written, since the return went Final. | 
**ImpactDigest** | **string** | Identifies the late changes found: two reads that find the same changed items and the same late transactions give the same digest, whatever asAt each was made at. Absent when the return is not Final. | [optional] 
**Acknowledged** | **bool** | Whether the late changes this digest identifies have been acknowledged: true when the latest acknowledgement recorded by asAt is of this digest. It goes back to false when the period&#39;s records change again. | 
**Figures** | [**List&lt;TaxLateChangeFigure&gt;**](TaxLateChangeFigure.md) | The headline figures of the return as it was finalised and as it stands. Empty when the return is not Final. | 
**ChangedItemCounts** | [**List&lt;TaxLateChangeItemCount&gt;**](TaxLateChangeItemCount.md) | The number of changed items at each level of the tax records. Empty when the return is not Final. | 
**ProvisionsCompared** | **bool** | Whether the provisions are among the items compared. False where the provisions of more than 12 valuation points would have to be computed again, in which case the other levels are still compared. | 
**LateTransactions** | [**List&lt;TaxLateTransaction&gt;**](TaxLateTransaction.md) | The transactions of the Fund&#39;s own portfolios, dated on or before the end of the tax period, that were added, amended or cancelled since the return went Final, ordered by portfolio and transaction id. At most 500 are listed. | 
**LateTransactionCount** | **int** | The number of late transactions, however many are listed. | 
**InstrumentEvents** | [**List&lt;TaxChangeCause&gt;**](TaxChangeCause.md) | The instrument events on instruments the Fund holds or has traded that were created, amended or cancelled since the return went Final. | 
**Corrections** | [**TaxLateChangeCorrections**](TaxLateChangeCorrections.md) |  | 
**Acknowledgements** | [**List&lt;TaxLateChangeAcknowledgement&gt;**](TaxLateChangeAcknowledgement.md) | The acknowledgements recorded against the return&#39;s late changes by asAt, oldest first. Each is of the late changes as they stood when it was made, which its impactDigest identifies. | 

```csharp
using Lusid.Sdk.Model;
using System;

TaxAccountingPeriod taxPeriod = new TaxAccountingPeriod();
string returnStatus = "returnStatus";
bool hasLateChanges = //"True";
string impactDigest = "example impactDigest";
bool acknowledged = //"True";
List<TaxLateChangeFigure> figures = new List<TaxLateChangeFigure>();
List<TaxLateChangeItemCount> changedItemCounts = new List<TaxLateChangeItemCount>();
bool provisionsCompared = //"True";
List<TaxLateTransaction> lateTransactions = new List<TaxLateTransaction>();
List<TaxChangeCause> instrumentEvents = new List<TaxChangeCause>();
TaxLateChangeCorrections corrections = new TaxLateChangeCorrections();
List<TaxLateChangeAcknowledgement> acknowledgements = new List<TaxLateChangeAcknowledgement>();

TaxLateChangeImpact taxLateChangeImpactInstance = new TaxLateChangeImpact(
    taxPeriod: taxPeriod,
    returnStatus: returnStatus,
    finalAsAt: finalAsAt,
    asAt: asAt,
    hasLateChanges: hasLateChanges,
    impactDigest: impactDigest,
    acknowledged: acknowledged,
    figures: figures,
    changedItemCounts: changedItemCounts,
    provisionsCompared: provisionsCompared,
    lateTransactions: lateTransactions,
    lateTransactionCount: lateTransactionCount,
    instrumentEvents: instrumentEvents,
    corrections: corrections,
    acknowledgements: acknowledgements);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

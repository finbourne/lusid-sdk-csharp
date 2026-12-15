# Lusid.Sdk.Model.ValuationPointDataResponse
The Valuation Point Data Response for the Fund and specified date.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Href** | **string** | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] 
**Type** | **string** | The Type of the associated Diary Entry (&#39;PeriodBoundary&#39;,&#39;ValuationPoint&#39;,&#39;Other&#39; or &#39;Adhoc&#39; when a diary entry wasn&#39;t used). Available values: PeriodBoundary, ValuationPoint, Other, Adhoc. | 
**Status** | **string** | The status of a Diary Entry of Type &#39;ValuationPoint&#39;. Defaults to &#39;Estimate&#39; when upserting a diary entry, moves to &#39;Candidate&#39; or &#39;Final&#39; when a ValuationPoint is accepted, and &#39;Final&#39; when it is finalised.  The status of a Diary Entry becomes &#39;Unofficial&#39; when a diary entry wasn&#39;t used. Available values: Undefined, Estimate, Final, Candidate, Rejected, Initialising, Unofficial. | 
**FundDetails** | [**FundDetails**](FundDetails.md) |  | 
**FundValuationPointData** | [**FundValuationPointData**](FundValuationPointData.md) |  | 
**ShareClassData** | [**List&lt;ShareClassData&gt;**](ShareClassData.md) | The data for all share classes in fund. Share classes are identified by their short codes. | 
**ValuationPointCode** | **string** | The code of the valuation point. | [optional] 
**PreviousValuationPointCode** | **string** | The code of the previous valuation point. | [optional] 
**ApportionmentResults** | [**List&lt;ApportionmentBreakdown&gt;**](ApportionmentBreakdown.md) | The apportionment results for the valuation point: one fund-level entry plus one entry per allocation group. Empty for a non-unitised fund, which has nothing to apportion. | [optional] 
**BucketSetResults** | [**List&lt;BucketSetResult&gt;**](BucketSetResult.md) | The bucket set results for the valuation point: for each bucket set, the per-node (fund and share class) buckets and NAV. A non-unitised fund has a fund node only. | [optional] 
**StagedModifications** | [**StagedModificationsInfo**](StagedModificationsInfo.md) |  | [optional] 
**IsBackfilled** | **bool** | Set to True if the Valuation Point has backfilled bucket set results, False otherwise. | [optional] 
**ApplyClearDown** | **bool** | Set to True if the Valuation Point applies a clear down, False otherwise. The Valuation Point shows its bucket values before the clear down, and the next Valuation Point opens from the balances after it. | [optional] 
**Diagnostics** | [**List&lt;ValuationPointDiagnostic&gt;**](ValuationPointDiagnostic.md) | Findings made while striking the valuation point that did not stop it but should be looked at, such as a fund structure holder whose declared sharing percentage in a member has drifted from the share its contributions make of that member&#39;s capital, or fees that failed to strike. Absent when there are none. | [optional] 
**BucketSetSeeds** | [**List&lt;BucketSetSeed&gt;**](BucketSetSeed.md) | The bucket set seeds set on the Valuation Point, when the request resolved to the Valuation Point itself. Null when it has none. | [optional] 
**PartnerInterestShares** | [**List&lt;PartnerInterestShare&gt;**](PartnerInterestShare.md) | How each partner interest (LP, GP or carry) this fund holds in a partnership-enabled fund structure member flowed when the valuation point was struck: from the member&#39;s booked partner allocation to the holder&#39;s line, from a dry run of it while the member has not booked, at a provisional share of committed capital while the member cannot be allocated, or at the sharing percentage the fund structure edge declares. Absent when the fund holds none. | [optional] 
**ApplyDeemedDisposals** | [**List&lt;DeemedDisposalSelection&gt;**](DeemedDisposalSelection.md) | The deemed disposal definitions the Valuation Point applies, in the order they run, when the request resolved to the Valuation Point itself, each with its mode, &#39;Recalculate&#39; or &#39;Fixed&#39;. Empty when it applies none. | [optional] 
**NextPeriodApportionment** | [**NextPeriodApportionment**](NextPeriodApportionment.md) |  | [optional] 
**Links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string href = "example href";
string type = "type";
string status = "status";
FundDetails fundDetails = new FundDetails();
FundValuationPointData fundValuationPointData = new FundValuationPointData();
List<ShareClassData> shareClassData = new List<ShareClassData>();
string valuationPointCode = "example valuationPointCode";
string previousValuationPointCode = "example previousValuationPointCode";
List<ApportionmentBreakdown> apportionmentResults = new List<ApportionmentBreakdown>();
List<BucketSetResult> bucketSetResults = new List<BucketSetResult>();
StagedModificationsInfo? stagedModifications = new StagedModificationsInfo();

bool isBackfilled = //"True";
bool applyClearDown = //"True";
List<ValuationPointDiagnostic> diagnostics = new List<ValuationPointDiagnostic>();
List<BucketSetSeed> bucketSetSeeds = new List<BucketSetSeed>();
List<PartnerInterestShare> partnerInterestShares = new List<PartnerInterestShare>();
List<DeemedDisposalSelection> applyDeemedDisposals = new List<DeemedDisposalSelection>();
NextPeriodApportionment? nextPeriodApportionment = new NextPeriodApportionment();

List<Link> links = new List<Link>();

ValuationPointDataResponse valuationPointDataResponseInstance = new ValuationPointDataResponse(
    href: href,
    type: type,
    status: status,
    fundDetails: fundDetails,
    fundValuationPointData: fundValuationPointData,
    shareClassData: shareClassData,
    valuationPointCode: valuationPointCode,
    previousValuationPointCode: previousValuationPointCode,
    apportionmentResults: apportionmentResults,
    bucketSetResults: bucketSetResults,
    stagedModifications: stagedModifications,
    isBackfilled: isBackfilled,
    applyClearDown: applyClearDown,
    diagnostics: diagnostics,
    bucketSetSeeds: bucketSetSeeds,
    partnerInterestShares: partnerInterestShares,
    applyDeemedDisposals: applyDeemedDisposals,
    nextPeriodApportionment: nextPeriodApportionment,
    links: links);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

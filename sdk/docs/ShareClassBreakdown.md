# Lusid.Sdk.Model.ShareClassBreakdown
The Valuation Point Data for a Share Class on a specified date.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackOut** | [**Dictionary&lt;string, ShareClassAmount&gt;**](ShareClassAmount.md) | Bucket of detail for the Valuation Point where data points have been &#39;backed out&#39;. | 
**Dealing** | [**ShareClassDealingBreakdown**](ShareClassDealingBreakdown.md) |  | 
**PnL** | [**ShareClassPnlBreakdown**](ShareClassPnlBreakdown.md) |  | 
**Gav** | [**ShareClassAmount**](ShareClassAmount.md) |  | 
**Fees** | [**Dictionary&lt;string, FeeAccrual&gt;**](FeeAccrual.md) | Bucket of detail for any &#39;Fees&#39; that have been charged in the selected period. | 
**Nav** | [**ShareClassAmount**](ShareClassAmount.md) |  | 
**Unitisation** | [**UnitisationData**](UnitisationData.md) |  | [optional] 
**Miscellaneous** | [**Dictionary&lt;string, ShareClassAmount&gt;**](ShareClassAmount.md) | Not used directly by the LUSID engines but serves as a holding area for any custom derived data points that may be useful in, for example, fee calculations). | [optional] 
**ShareClassToFundFxRate** | **decimal** | The fx rate from the Share Class currency to the fund currency at this valuation point. | 
**CapitalRatio** | **decimal** | The proportion of the fund&#39;s non-class-specific P&amp;L apportioned to this share class. Sums to 1 across the fund&#39;s share classes. | 
**PreviousShareClassBreakdown** | [**PreviousShareClassBreakdown**](PreviousShareClassBreakdown.md) |  | 
**SeriesBreakdowns** | [**List&lt;SeriesBreakdown&gt;**](SeriesBreakdown.md) | The share class NAV split across the series within the share class, one entry per series. Empty for a share class without series. | [optional] 
**NavInMinorUnits** | **decimal?** | The share class NAV in the minor units of the fund&#39;s currency, for display and reporting. The figures of a fund&#39;s share classes are shared so that they add up to the fund NAV. Prices, the next valuation point&#39;s opening NAV and holding funds are worked out from the NAV, which is not rounded, and never from this figure. Absent on a valuation point stored before this figure was. | [optional] 
**Closure** | [**ShareClassClosure**](ShareClassClosure.md) |  | [optional] 
**ApportionedClosureResidual** | [**ShareClassAmount**](ShareClassAmount.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

Dictionary<string, ShareClassAmount> backOut = new Dictionary<string, ShareClassAmount>();
ShareClassDealingBreakdown dealing = new ShareClassDealingBreakdown();
ShareClassPnlBreakdown pnL = new ShareClassPnlBreakdown();
ShareClassAmount gav = new ShareClassAmount();
Dictionary<string, FeeAccrual> fees = new Dictionary<string, FeeAccrual>();
ShareClassAmount nav = new ShareClassAmount();
UnitisationData? unitisation = new UnitisationData();

Dictionary<string, ShareClassAmount> miscellaneous = new Dictionary<string, ShareClassAmount>();decimal shareClassToFundFxRate = "shareClassToFundFxRate";
decimal capitalRatio = "capitalRatio";

PreviousShareClassBreakdown previousShareClassBreakdown = new PreviousShareClassBreakdown();
List<SeriesBreakdown> seriesBreakdowns = new List<SeriesBreakdown>();
ShareClassClosure? closure = new ShareClassClosure();

ShareClassAmount? apportionedClosureResidual = new ShareClassAmount();


ShareClassBreakdown shareClassBreakdownInstance = new ShareClassBreakdown(
    backOut: backOut,
    dealing: dealing,
    pnL: pnL,
    gav: gav,
    fees: fees,
    nav: nav,
    unitisation: unitisation,
    miscellaneous: miscellaneous,
    shareClassToFundFxRate: shareClassToFundFxRate,
    capitalRatio: capitalRatio,
    previousShareClassBreakdown: previousShareClassBreakdown,
    seriesBreakdowns: seriesBreakdowns,
    navInMinorUnits: navInMinorUnits,
    closure: closure,
    apportionedClosureResidual: apportionedClosureResidual);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.FundValuationPointData
The Valuation Point Data for a Fund on a specified date.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BackOut** | [**Dictionary&lt;string, FundAmount&gt;**](FundAmount.md) | Bucket of detail for the Valuation Point where data points have been &#39;backed out&#39;. | 
**Dealing** | [**Dictionary&lt;string, FundAmount&gt;**](FundAmount.md) | Bucket of detail for any &#39;Dealing&#39; that has occurred inside the queried period. | 
**PnL** | [**FundPnlBreakdown**](FundPnlBreakdown.md) |  | 
**Gav** | **decimal** | The Gross Asset Value of the Fund or Share Class at the Valuation Point. This is effectively a summation of all Trial balance entries linked to accounts of types &#39;Asset&#39; and &#39;Liabilities&#39;. | 
**Fees** | [**Dictionary&lt;string, FeeAccrual&gt;**](FeeAccrual.md) | Bucket of detail for any &#39;Fees&#39; that have been charged in the selected period. | 
**Nav** | **decimal** | The Net Asset Value of the Fund or Share Class at the Valuation Point. This represents the GAV with any fees applied in the period. | 
**Miscellaneous** | [**Dictionary&lt;string, FundAmount&gt;**](FundAmount.md) | Not used directly by the LUSID engines but serves as a holding area for any custom derived data points that may be useful in, for example, fee calculations). | [optional] 
**PreviousValuationPointData** | [**PreviousFundValuationPointData**](PreviousFundValuationPointData.md) |  | [optional] 
**PartnershipAccounting** | [**PartnershipAccountingValuationPointData**](PartnershipAccountingValuationPointData.md) |  | [optional] 
**ClosureResidual** | **decimal** | The residual NAV written off the fund&#39;s zero-unit share classes at this valuation point, in the fund currency: the sum of the classes&#39; written-off closure residuals, apportioned to the remaining classes by capital ratio as fund-level P&amp;L and recorded by system journal entry lines on the NAV type&#39;s share class closure residual account, one under each class&#39;s key and one at fund level. Zero when none was written off. | [optional] 
**UnapportionedPnl** | **decimal** | The fund-level P&amp;L no share class took, accumulated over valuation points: fund P&amp;L struck while no class had a share of the fund&#39;s capital and none was known to have closed last. Fund P&amp;L struck once every class has closed goes to the share classes last to close, not here. The fund NAV carries it; the class NAVs do not. A share class&#39;s closure residual is never part of it: a residual no class can take stays on its class. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

Dictionary<string, FundAmount> backOut = new Dictionary<string, FundAmount>();
Dictionary<string, FundAmount> dealing = new Dictionary<string, FundAmount>();
FundPnlBreakdown pnL = new FundPnlBreakdown();decimal gav = "gav";

Dictionary<string, FeeAccrual> fees = new Dictionary<string, FeeAccrual>();decimal nav = "nav";

Dictionary<string, FundAmount> miscellaneous = new Dictionary<string, FundAmount>();
PreviousFundValuationPointData? previousValuationPointData = new PreviousFundValuationPointData();

PartnershipAccountingValuationPointData? partnershipAccounting = new PartnershipAccountingValuationPointData();
decimal? closureResidual = "example closureResidual";decimal? unapportionedPnl = "example unapportionedPnl";

FundValuationPointData fundValuationPointDataInstance = new FundValuationPointData(
    backOut: backOut,
    dealing: dealing,
    pnL: pnL,
    gav: gav,
    fees: fees,
    nav: nav,
    miscellaneous: miscellaneous,
    previousValuationPointData: previousValuationPointData,
    partnershipAccounting: partnershipAccounting,
    closureResidual: closureResidual,
    unapportionedPnl: unapportionedPnl);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

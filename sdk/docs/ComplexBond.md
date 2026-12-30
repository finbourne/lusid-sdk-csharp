# Lusid.Sdk.Model.ComplexBond
LUSID representation of a Complex Bond.  Including Floating, Fixed-to-float, Sinkable, Callable, Puttable, and Mortgage Backed Securities.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstrumentType** | **string** | Available values: QuotedSecurity, InterestRateSwap, FxForward, Future, ExoticInstrument, FxOption, CreditDefaultSwap, InterestRateSwaption, Bond, EquityOption, FixedLeg, FloatingLeg, BespokeCashFlowsLeg, Unknown, TermDeposit, ContractForDifference, EquitySwap, CashPerpetual, CapFloor, CashSettled, CdsIndex, Basket, FundingLeg, FxSwap, ForwardRateAgreement, SimpleInstrument, Repo, Equity, ExchangeTradedOption, ReferenceInstrument, ComplexBond, InflationLinkedBond, InflationSwap, SimpleCashFlowLoan, TotalReturnSwap, InflationLeg, FundShareClass, FlexibleLoan, UnsettledCash, Cash, MasteredInstrument, LoanFacility, FlexibleDeposit, FlexibleRepo, ToBeAnnounced, VolatilitySwap, ToBeAnnouncedOption, CommodityForward, BondOption, CdsOption, CommodityCalendarSwap, BondForward, PreferredShare, CapitalInterest, WholeLoanFacility, StripBond. | 
**Identifiers** | **Dictionary&lt;string, string&gt;** | External market codes and identifiers for the bond, e.g. ISIN. | [optional] 
**CalculationType** | **string** | The calculation type applied to the bond coupon amount. This is required for bonds that have a particular type of computing the period coupon, such as simple compounding,  irregular coupons etc.  The default CalculationType is &#x60;Standard&#x60;, which returns a coupon amount equal to Principal * Coupon Rate / Coupon Frequency. Coupon Frequency is 12M / Payment Frequency.  Payment Frequency can be 1M, 3M, 6M, 12M etc. So Coupon Frequency can be 12, 4, 2, 1 respectively.  A &#x60;Standard&#x60; coupon stays Principal * Coupon Rate / Coupon Frequency on every regular (non-stub) period whatever the day count convention, while the accrued interest follows the day count.  So on an Act360 or Act365 bond the accrued interest on the day before a payment can be more or less than the coupon.  Use &#x60;DayCountCoupon&#x60; when each coupon is Principal * Coupon Rate * YearFraction(accrual start date, accrual end date), so that it equals the interest accrued over the period.  On an asset-backed bond &#x60;Standard&#x60; pays Principal * Coupon Rate * YearFraction(accrual start date, accrual end date) on the outstanding face. Use &#x60;StandardRateOverFrequency&#x60; for an asset-backed bond that pays Principal * Coupon Rate / Coupon Frequency on the outstanding face on every regular period; its accrued interest builds evenly to the coupon over the days of each regular period, so it equals the coupon at the period end, and its stubs are as under &#x60;Standard&#x60;. A bond that is not asset-backed pays and accrues exactly as under &#x60;Standard&#x60;.    Supported string (enumeration) values are: [Standard, DayCountCoupon, NoCalculationFloater, BrazilFixedCoupon, StandardWithCappedAccruedInterest, StandardRateOverFrequency]. | [optional] 
**Schedules** | [**List&lt;Schedule&gt;**](Schedule.md) | schedules. | [optional] 
**OriginalIssuePrice** | **decimal?** | The price the complex bond was issued at. This is to be entered as a percentage of par, for example a value of 98.5 would represent 98.5%. | [optional] 
**ParPerUnit** | **decimal?** | Optional value used to scale accrued interest and coupon amounts only (not CleanPV), in addition to  currentNotional and units. If you do not set this field, the value is 1 and no amount changes.  A model that calculates the price from the cash flows, for example Discounting, includes the scaled coupons   in the PV and thus in the CleanPV. The CleanPV exclusion applies to a quoted price. | [optional] 
**IssueDate** | **DateTimeOffset?** | The date the bond was issued to the market. This may be after the StartDate (dated date) from which interest accrues, for example for agency mortgage-backed securities. The payment schedule is unchanged, but no coupon entitlement (ex-dividend) date can fall before this date: a buyer settling on the issue date is entitled to the first coupon, and accrued interest includes completed-but-unpaid coupons until their entitlement passes. | [optional] 
**Underlying** | [**LusidInstrument**](LusidInstrument.md) |  | [optional] 
**RoundingConventions** | [**List&lt;RoundingConvention&gt;**](RoundingConvention.md) | Rounding conventions for analytics, if any. | [optional] 
**AssetBacked** | **bool?** | If this flag is set to true, then the outstanding notional and principal repayments will be calculated based  on pool factors in the quote store. Usually AssetBacked bonds also require a RollConvention setting of   within the FlowConventions any given rates schedule (to ensure payment dates always happen on the same day  of the month) and US Agency MBSs with Pay Delay features also require their rates schedules to include an  ExDividendConfiguration to drive the lag between interest accrual and payment. | [optional] 
**AssetPoolIdentifier** | **string** | Identifier used to retrieve pool factor information about this bond from the quote store. This is typically  the bond&#39;s ISIN, but can also be ClientInternal. Please ensure you align the MarketDataKeyRule with the  correct Quote (Quote.ClientInternal.* or Quote.Isin.*) | [optional] 
**PoolFactorFrequency** | **string** | Optional. How often the pool factor is applied on an asset-backed bond, as a whole number of months written  like \&quot;1M\&quot;, when that is more often than the bond pays. Each coupon period is cut into sub-periods of this  length. The principal, write-off and deferral flows follow the pool factor of each sub-period, and the coupon  is paid on the average pool factor of the sub-periods weighted by their year fractions. Leave it empty to  apply the pool factor once for each coupon period, as before. Only a fixed rate asset-backed bond with  explicit flow conventions accepts it. Valuation off the holding current face (MbsValuationUsingHoldingCurrentFace) is not supported with it yet. | [optional] 
**TradingConventions** | [**TradingConventions**](TradingConventions.md) |  | [optional] 
**TimeZoneConventions** | [**TimeZoneConventions**](TimeZoneConventions.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

Dictionary<string, string> identifiers = new Dictionary<string, string>();
string calculationType = "example calculationType";
List<Schedule> schedules = new List<Schedule>();
LusidInstrument? underlying = new LusidInstrument();

List<RoundingConvention> roundingConventions = new List<RoundingConvention>();
bool? assetBacked = //"True";
string assetPoolIdentifier = "example assetPoolIdentifier";
string poolFactorFrequency = "example poolFactorFrequency";
TradingConventions? tradingConventions = new TradingConventions();

TimeZoneConventions? timeZoneConventions = new TimeZoneConventions();


ComplexBond complexBondInstance = new ComplexBond(
    identifiers: identifiers,
    calculationType: calculationType,
    schedules: schedules,
    originalIssuePrice: originalIssuePrice,
    parPerUnit: parPerUnit,
    issueDate: issueDate,
    underlying: underlying,
    roundingConventions: roundingConventions,
    assetBacked: assetBacked,
    assetPoolIdentifier: assetPoolIdentifier,
    poolFactorFrequency: poolFactorFrequency,
    tradingConventions: tradingConventions,
    timeZoneConventions: timeZoneConventions);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

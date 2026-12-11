# Lusid.Sdk.Model.OptionExerciseCashEvent
Event for cash option exercises.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstrumentEventType** | **string** | The Type of Event. Available values: TransitionEvent, InformationalEvent, OpenEvent, CloseEvent, StockSplitEvent, BondDefaultEvent, CashDividendEvent, AmortisationEvent, CashFlowEvent, ExerciseEvent, ResetEvent, TriggerEvent, RawVendorEvent, InformationalErrorEvent, BondCouponEvent, DividendReinvestmentEvent, AccumulationEvent, BondPrincipalEvent, DividendOptionEvent, MaturityEvent, FxForwardSettlementEvent, ExpiryEvent, ScripDividendEvent, StockDividendEvent, ReverseStockSplitEvent, CapitalDistributionEvent, SpinOffEvent, MergerEvent, FutureExpiryEvent, SwapCashFlowEvent, SwapPrincipalEvent, CreditPremiumCashFlowEvent, CdsCreditEvent, CdxCreditEvent, MbsCouponEvent, MbsPrincipalEvent, BonusIssueEvent, MbsPrincipalWriteOffEvent, MbsInterestDeferralEvent, MbsInterestShortfallEvent, TenderEvent, CallOnIntermediateSecuritiesEvent, IntermediateSecuritiesDistributionEvent, OptionExercisePhysicalEvent, OptionExerciseCashEvent, ProtectionPayoutCashFlowEvent, TermDepositInterestEvent, TermDepositPrincipalEvent, EarlyRedemptionEvent, FutureMarkToMarketEvent, AdjustGlobalCommitmentEvent, ContractInitialisationEvent, DrawdownEvent, LoanInterestRepaymentEvent, UpdateDepositAmountEvent, LoanPrincipalRepaymentEvent, DepositInterestPaymentEvent, DepositCloseEvent, LoanFacilityContractRolloverEvent, RepurchaseOfferEvent, RepoPartialClosureEvent, RepoCashFlowEvent, FlexibleRepoInterestPaymentEvent, FlexibleRepoCashFlowEvent, FlexibleRepoCollateralEvent, ConversionEvent, FlexibleRepoPartialClosureEvent, FlexibleRepoFullClosureEvent, CapletFloorletCashFlowEvent, EarlyCloseOutEvent, DepositRollEvent, ConsentEvent, DrawingEvent, CapitalGainsDistributionEvent, ExchangeOfferEvent, DutchAuctionEvent, WorthlessEvent, PutRedemptionEvent, LoanFacilityDelayedCompensationPaymentEvent, InterestPaymentEvent, PriorityIssueEvent, ClassActionEvent, BankruptcyEvent, LiquidationPaymentEvent, PartialDefeasanceEvent, SecurityWriteOffEvent, WarrantsExerciseEvent, PariPassuEvent, ChangeEvent, PikBondCouponEvent, PikBondCashCouponEvent, PikBondInterestCapitalisationEvent, PikBondPrincipalEvent, DelistingEvent, PikBondInterestEvent, CommodityForwardCashSettlementEvent, PaymentInKindEvent, CommodityForwardPhysicalSettlementEvent, CancelSwapEvent, BondOptionTerminationEvent, TerminationEvent, CommodityCalendarSwapCashFlowEvent, DepositSweepEvent, BondForwardCashSettlementEvent, BondForwardTerminationEvent, AmendCommitmentEvent, CapitalCallEvent, FundDistributionEvent, NavReportEvent, DividendSuspensionEvent, LoanInterestCapitalisationEvent, TotalReturnSwapCashFlowEvent, GlobalLoanFacilityReinitialisationEvent, InvestorLoanFacilityReinitialisationEvent, CapitalCallReceiptEvent, RecallableCapitalExpiryEvent, CapitalInterestTransferEvent, FacilityDrawEvent, FacilityRepaymentEvent, FacilityInterestEvent, FacilityCommitmentFeeEvent, InstalmentCallEvent, DepositInterestCapitalisationEvent, PartialRedemptionWithoutReductionOfNominalValueEvent, StripBondCashflowEvent, CapitalisationEvent, SharesPremiumDividendEvent, CashDistributionFromNonEligibleSecuritiesSalesEvent, InflationIndexationEvent, InterestPaymentWithPrincipalEvent, IncreaseInValueEvent, FlexibleRepoCollateralSubstitutionEvent, DecreaseInValueEvent, OddLotSalePurchaseEvent, FullCallEvent, PartialCallEvent, CashOnAccountEvent, InformationNoticeEvent, MbsMaturityEvent. | 
**CashFlowPerUnit** | **decimal?** | The cash amount settled for each unit of the option held. This is a cash amount, not a rate:  it is taken as supplied and multiplied by the units held, with no further scaling and no  discounting applied.                For an interest rate swaption the strike is a rate, so the caller computes the settlement  themselves and passes the result, for example  notional x (marketRate - strikeRate) x annuity. Supplying the raw rate instead yields a  settlement smaller than intended by a factor of the notional. | [optional] 
**ExerciseDate** | **DateTimeOffset?** | The exercise date of the option. | [optional] 
**DeliveryDate** | **DateTimeOffset?** | The delivery date of the option. | [optional] 
**ExerciseType** | **string** | The optionality type of the underlying option. Available values: None, European, Bermudan, American. | 
**MaturityDate** | **DateTimeOffset** | The maturity date of the option.  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] 
**Moneyness** | **string** | The moneyness of the option. Available values: Unknown, InTheMoney, OutOfTheMoney, AtTheMoney. | [optional] 
**OptionExerciseElections** | [**List&lt;OptionExerciseElection&gt;**](OptionExerciseElection.md) | Option exercise election for this OptionExercisePhysicalEvent. | 
**OptionType** | **string** | Type of optionality that is present. Available values: None, Call, Put. | 
**StartDate** | **DateTimeOffset** | The start date of the option.  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] 
**StrikeCurrency** | **string** | The strike currency of the equity option. | 
**StrikePerUnit** | **decimal** | The strike of the equity option times the number of shares to exchange if exercised. | 
**UnderlyingValuePerUnit** | **decimal?** | The underlying price times the number of shares to exchange if exercised. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string exerciseType = "exerciseType";
string moneyness = "example moneyness";
List<OptionExerciseElection> optionExerciseElections = new List<OptionExerciseElection>();
string optionType = "optionType";
string strikeCurrency = "strikeCurrency";decimal strikePerUnit = "strikePerUnit";


OptionExerciseCashEvent optionExerciseCashEventInstance = new OptionExerciseCashEvent(
    cashFlowPerUnit: cashFlowPerUnit,
    exerciseDate: exerciseDate,
    deliveryDate: deliveryDate,
    exerciseType: exerciseType,
    maturityDate: maturityDate,
    moneyness: moneyness,
    optionExerciseElections: optionExerciseElections,
    optionType: optionType,
    startDate: startDate,
    strikeCurrency: strikeCurrency,
    strikePerUnit: strikePerUnit,
    underlyingValuePerUnit: underlyingValuePerUnit);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

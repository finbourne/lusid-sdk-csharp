# Lusid.Sdk.Model.FxForwardSettlementEvent
Settlement for FX Forward, including NDF and deliverable.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstrumentEventType** | **string** | The Type of Event. Available values: TransitionEvent, InformationalEvent, OpenEvent, CloseEvent, StockSplitEvent, BondDefaultEvent, CashDividendEvent, AmortisationEvent, CashFlowEvent, ExerciseEvent, ResetEvent, TriggerEvent, RawVendorEvent, InformationalErrorEvent, BondCouponEvent, DividendReinvestmentEvent, AccumulationEvent, BondPrincipalEvent, DividendOptionEvent, MaturityEvent, FxForwardSettlementEvent, ExpiryEvent, ScripDividendEvent, StockDividendEvent, ReverseStockSplitEvent, CapitalDistributionEvent, SpinOffEvent, MergerEvent, FutureExpiryEvent, SwapCashFlowEvent, SwapPrincipalEvent, CreditPremiumCashFlowEvent, CdsCreditEvent, CdxCreditEvent, MbsCouponEvent, MbsPrincipalEvent, BonusIssueEvent, MbsPrincipalWriteOffEvent, MbsInterestDeferralEvent, MbsInterestShortfallEvent, TenderEvent, CallOnIntermediateSecuritiesEvent, IntermediateSecuritiesDistributionEvent, OptionExercisePhysicalEvent, OptionExerciseCashEvent, ProtectionPayoutCashFlowEvent, TermDepositInterestEvent, TermDepositPrincipalEvent, EarlyRedemptionEvent, FutureMarkToMarketEvent, AdjustGlobalCommitmentEvent, ContractInitialisationEvent, DrawdownEvent, LoanInterestRepaymentEvent, UpdateDepositAmountEvent, LoanPrincipalRepaymentEvent, DepositInterestPaymentEvent, DepositCloseEvent, LoanFacilityContractRolloverEvent, RepurchaseOfferEvent, RepoPartialClosureEvent, RepoCashFlowEvent, FlexibleRepoInterestPaymentEvent, FlexibleRepoCashFlowEvent, FlexibleRepoCollateralEvent, ConversionEvent, FlexibleRepoPartialClosureEvent, FlexibleRepoFullClosureEvent, CapletFloorletCashFlowEvent, EarlyCloseOutEvent, DepositRollEvent, ConsentEvent, DrawingEvent, CapitalGainsDistributionEvent, ExchangeOfferEvent, DutchAuctionEvent, WorthlessEvent, PutRedemptionEvent, LoanFacilityDelayedCompensationPaymentEvent, InterestPaymentEvent, PriorityIssueEvent, ClassActionEvent, BankruptcyEvent, LiquidationPaymentEvent, PartialDefeasanceEvent, SecurityWriteOffEvent, WarrantsExerciseEvent, PariPassuEvent, ChangeEvent, PikBondCouponEvent, PikBondCashCouponEvent, PikBondInterestCapitalisationEvent, PikBondPrincipalEvent, DelistingEvent, PikBondInterestEvent, CommodityForwardCashSettlementEvent, PaymentInKindEvent, CommodityForwardPhysicalSettlementEvent, CancelSwapEvent, BondOptionTerminationEvent, TerminationEvent, CommodityCalendarSwapCashFlowEvent, DepositSweepEvent, BondForwardCashSettlementEvent, BondForwardTerminationEvent, AmendCommitmentEvent, CapitalCallEvent, FundDistributionEvent, NavReportEvent, DividendSuspensionEvent, LoanInterestCapitalisationEvent, TotalReturnSwapCashFlowEvent, GlobalLoanFacilityReinitialisationEvent, InvestorLoanFacilityReinitialisationEvent, CapitalCallReceiptEvent, RecallableCapitalExpiryEvent, CapitalInterestTransferEvent, FacilityDrawEvent, FacilityRepaymentEvent, FacilityInterestEvent, FacilityCommitmentFeeEvent, InstalmentCallEvent, DepositInterestCapitalisationEvent, PartialRedemptionWithoutReductionOfNominalValueEvent, StripBondCashflowEvent, CapitalisationEvent, SharesPremiumDividendEvent, CashDistributionFromNonEligibleSecuritiesSalesEvent, InflationIndexationEvent, InterestPaymentWithPrincipalEvent, IncreaseInValueEvent, FlexibleRepoCollateralSubstitutionEvent, DecreaseInValueEvent, OddLotSalePurchaseEvent, FullCallEvent, PartialCallEvent, CashOnAccountEvent, InformationNoticeEvent, MbsMaturityEvent. | 
**MaturityDate** | **DateTimeOffset** | Maturity date of the forward  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] 
**DomAmountPerUnit** | **decimal** | Amount per unit in the DomCcy (domestic currency) | 
**DomCcy** | **string** | The domestic currency of the forward | 
**FgnAmountPerUnit** | **decimal** | Amount per unit in the FgnCcy (foreign currency) | 
**FgnCcy** | **string** | The foreign currency of the forward. | 
**IsNdf** | **bool** | Is this settlement corresponding to a deliverable forward, or an NDF | 
**FixingDate** | **DateTimeOffset?** | Optional. Required if the event is an NDF (i.e. if IsNdf &#x3D; true). For an NDF it must be strictly earlier  than MaturityDate; a FixingDate equal to MaturityDate is rejected.  Date of the FxRate fixings. | [optional] 
**SettlementCcy** | **string** | Optional.  If omitted, the domestic currency (DomCcy) is used.  May be set to either DomCcy or FgnCcy, or a third currency. | [optional] 
**CashFlowPerUnit** | **decimal?** | Optional.  Required if the event is an NDF (i.e. if IsNdf &#x3D; true).  CashFlow per unit.  Paid in the SettlementCcy. | [optional] 
**DomesticToForeignRate** | **decimal?** | Domestic currency to foreign currency FX rate.  Not required, only used to override quotes. | [optional] 
**DomesticToSettlementRate** | **decimal?** | Domestic currency to settlement currency FX rate  Not required, only used to override quotes. | [optional] 
**ForeignToSettlementRate** | **decimal?** | Foreign currency to settlement currency FX rate  Not required, only used to override quotes. | [optional] [readonly] 

```csharp
using Lusid.Sdk.Model;
using System;
decimal domAmountPerUnit = "domAmountPerUnit";

string domCcy = "domCcy";decimal fgnAmountPerUnit = "fgnAmountPerUnit";

string fgnCcy = "fgnCcy";
bool isNdf = //"True";
string settlementCcy = "example settlementCcy";

FxForwardSettlementEvent fxForwardSettlementEventInstance = new FxForwardSettlementEvent(
    maturityDate: maturityDate,
    domAmountPerUnit: domAmountPerUnit,
    domCcy: domCcy,
    fgnAmountPerUnit: fgnAmountPerUnit,
    fgnCcy: fgnCcy,
    isNdf: isNdf,
    fixingDate: fixingDate,
    settlementCcy: settlementCcy,
    cashFlowPerUnit: cashFlowPerUnit,
    domesticToForeignRate: domesticToForeignRate,
    domesticToSettlementRate: domesticToSettlementRate,
    foreignToSettlementRate: foreignToSettlementRate);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

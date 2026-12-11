# Lusid.Sdk.Model.OddLotSalePurchaseEvent
Odd Lot Sale/Purchase Event (ODLT): a voluntary offer under which the holder of an odd lot may sell the  instructed units to the issuer for cash (a CashOfferElection, usually one per holding-size band with its own  price), buy extra units of the same instrument from the issuer to round the holding up (the SubscribeElection at  buyUpPrice), or lapse (the LapseElection, always the default).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstrumentEventType** | **string** | The Type of Event. Available values: TransitionEvent, InformationalEvent, OpenEvent, CloseEvent, StockSplitEvent, BondDefaultEvent, CashDividendEvent, AmortisationEvent, CashFlowEvent, ExerciseEvent, ResetEvent, TriggerEvent, RawVendorEvent, InformationalErrorEvent, BondCouponEvent, DividendReinvestmentEvent, AccumulationEvent, BondPrincipalEvent, DividendOptionEvent, MaturityEvent, FxForwardSettlementEvent, ExpiryEvent, ScripDividendEvent, StockDividendEvent, ReverseStockSplitEvent, CapitalDistributionEvent, SpinOffEvent, MergerEvent, FutureExpiryEvent, SwapCashFlowEvent, SwapPrincipalEvent, CreditPremiumCashFlowEvent, CdsCreditEvent, CdxCreditEvent, MbsCouponEvent, MbsPrincipalEvent, BonusIssueEvent, MbsPrincipalWriteOffEvent, MbsInterestDeferralEvent, MbsInterestShortfallEvent, TenderEvent, CallOnIntermediateSecuritiesEvent, IntermediateSecuritiesDistributionEvent, OptionExercisePhysicalEvent, OptionExerciseCashEvent, ProtectionPayoutCashFlowEvent, TermDepositInterestEvent, TermDepositPrincipalEvent, EarlyRedemptionEvent, FutureMarkToMarketEvent, AdjustGlobalCommitmentEvent, ContractInitialisationEvent, DrawdownEvent, LoanInterestRepaymentEvent, UpdateDepositAmountEvent, LoanPrincipalRepaymentEvent, DepositInterestPaymentEvent, DepositCloseEvent, LoanFacilityContractRolloverEvent, RepurchaseOfferEvent, RepoPartialClosureEvent, RepoCashFlowEvent, FlexibleRepoInterestPaymentEvent, FlexibleRepoCashFlowEvent, FlexibleRepoCollateralEvent, ConversionEvent, FlexibleRepoPartialClosureEvent, FlexibleRepoFullClosureEvent, CapletFloorletCashFlowEvent, EarlyCloseOutEvent, DepositRollEvent, ConsentEvent, DrawingEvent, CapitalGainsDistributionEvent, ExchangeOfferEvent, DutchAuctionEvent, WorthlessEvent, PutRedemptionEvent, LoanFacilityDelayedCompensationPaymentEvent, InterestPaymentEvent, PriorityIssueEvent, ClassActionEvent, BankruptcyEvent, LiquidationPaymentEvent, PartialDefeasanceEvent, SecurityWriteOffEvent, WarrantsExerciseEvent, PariPassuEvent, ChangeEvent, PikBondCouponEvent, PikBondCashCouponEvent, PikBondInterestCapitalisationEvent, PikBondPrincipalEvent, DelistingEvent, PikBondInterestEvent, CommodityForwardCashSettlementEvent, PaymentInKindEvent, CommodityForwardPhysicalSettlementEvent, CancelSwapEvent, BondOptionTerminationEvent, TerminationEvent, CommodityCalendarSwapCashFlowEvent, DepositSweepEvent, BondForwardCashSettlementEvent, BondForwardTerminationEvent, AmendCommitmentEvent, CapitalCallEvent, FundDistributionEvent, NavReportEvent, DividendSuspensionEvent, LoanInterestCapitalisationEvent, TotalReturnSwapCashFlowEvent, GlobalLoanFacilityReinitialisationEvent, InvestorLoanFacilityReinitialisationEvent, CapitalCallReceiptEvent, RecallableCapitalExpiryEvent, CapitalInterestTransferEvent, FacilityDrawEvent, FacilityRepaymentEvent, FacilityInterestEvent, FacilityCommitmentFeeEvent, InstalmentCallEvent, DepositInterestCapitalisationEvent, PartialRedemptionWithoutReductionOfNominalValueEvent, StripBondCashflowEvent, CapitalisationEvent, SharesPremiumDividendEvent, CashDistributionFromNonEligibleSecuritiesSalesEvent, InflationIndexationEvent, InterestPaymentWithPrincipalEvent, IncreaseInValueEvent, FlexibleRepoCollateralSubstitutionEvent, DecreaseInValueEvent, OddLotSalePurchaseEvent, FullCallEvent, PartialCallEvent, CashOnAccountEvent, InformationNoticeEvent, MbsMaturityEvent. | 
**PaymentDate** | **DateTimeOffset** | The date on which the sale cash, or the buy-up cash and units, settle.  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] 
**MarketDeadlineDate** | **DateTimeOffset** | The issuer&#39;s deadline for instructions, and the entitlement date. Must be on or before PaymentDate.  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] 
**ResponseDeadlineDate** | **DateTimeOffset?** | The account servicer&#39;s deadline for instructions. Optional; when set, must be on or before  MarketDeadlineDate. Defaults to MarketDeadlineDate when not supplied. | [optional] 
**ProrationRate** | **decimal** | The fraction of the instructed quantity the issuer accepts on every election without its own rate in  ElectionProrationRates. Defaults to 1. Must be greater than 0 and less than or equal to 1. | [optional] 
**ElectionProrationRates** | [**List&lt;ElectionProrationRate&gt;**](ElectionProrationRate.md) | Optional proration rate per option, keyed by election key. An entry overrides ProrationRate for that  election; an option without an entry uses ProrationRate. Each key must name a CashOfferElection or  SubscribeElection of this event, once, with a rate greater than 0 and less than or equal to 1. | [optional] 
**CashOfferElections** | [**List&lt;CashOfferElection&gt;**](CashOfferElection.md) | The sale options, one per price offered (usually one per holding-size band). The holder sells the instructed  units to the issuer at the election&#39;s cashOfferPrice per unit. A cashOfferPrice of zero means the price is not  yet announced; the event is then Incomplete and no sale is generated until a re-upsert supplies it.    - None may be the default, and at most one election on the event may be chosen.    - At least one CashOfferElection or SubscribeElection must be supplied. | [optional] 
**SubscribeElections** | [**List&lt;SubscribeElection&gt;**](SubscribeElection.md) | The buy-up option, at most one. The holder buys the instructed number of extra units of the same instrument  from the issuer at BuyUpPrice. May not be the default. | [optional] 
**BuyUpPrice** | **decimal?** | Money per unit the holder pays on the buy-up, in BuyUpCurrency. Optional; zero or more when set. Null or zero  means the price is not yet announced, so the event is Incomplete and no buy-up is generated. Must be null  when there is no SubscribeElection. | [optional] 
**BuyUpCurrency** | **string** | The currency of the buy-up price. Required when a SubscribeElection is supplied; must be null otherwise. | [optional] 
**LapseElections** | [**List&lt;LapseElection&gt;**](LapseElection.md) | The lapse option. Exactly one must be supplied, and it must be the default. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;
decimal? prorationRate = "example prorationRate";
List<ElectionProrationRate> electionProrationRates = new List<ElectionProrationRate>();
List<CashOfferElection> cashOfferElections = new List<CashOfferElection>();
List<SubscribeElection> subscribeElections = new List<SubscribeElection>();
string buyUpCurrency = "example buyUpCurrency";
List<LapseElection> lapseElections = new List<LapseElection>();

OddLotSalePurchaseEvent oddLotSalePurchaseEventInstance = new OddLotSalePurchaseEvent(
    paymentDate: paymentDate,
    marketDeadlineDate: marketDeadlineDate,
    responseDeadlineDate: responseDeadlineDate,
    prorationRate: prorationRate,
    electionProrationRates: electionProrationRates,
    cashOfferElections: cashOfferElections,
    subscribeElections: subscribeElections,
    buyUpPrice: buyUpPrice,
    buyUpCurrency: buyUpCurrency,
    lapseElections: lapseElections);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

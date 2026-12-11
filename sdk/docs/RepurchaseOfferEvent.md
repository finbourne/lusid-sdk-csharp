# Lusid.Sdk.Model.RepurchaseOfferEvent
Representation of a repurchase offer corporate action.  Represents an offer by the issuer to repurchase its own shares from a shareholder at a given price.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstrumentEventType** | **string** | The Type of Event. Available values: TransitionEvent, InformationalEvent, OpenEvent, CloseEvent, StockSplitEvent, BondDefaultEvent, CashDividendEvent, AmortisationEvent, CashFlowEvent, ExerciseEvent, ResetEvent, TriggerEvent, RawVendorEvent, InformationalErrorEvent, BondCouponEvent, DividendReinvestmentEvent, AccumulationEvent, BondPrincipalEvent, DividendOptionEvent, MaturityEvent, FxForwardSettlementEvent, ExpiryEvent, ScripDividendEvent, StockDividendEvent, ReverseStockSplitEvent, CapitalDistributionEvent, SpinOffEvent, MergerEvent, FutureExpiryEvent, SwapCashFlowEvent, SwapPrincipalEvent, CreditPremiumCashFlowEvent, CdsCreditEvent, CdxCreditEvent, MbsCouponEvent, MbsPrincipalEvent, BonusIssueEvent, MbsPrincipalWriteOffEvent, MbsInterestDeferralEvent, MbsInterestShortfallEvent, TenderEvent, CallOnIntermediateSecuritiesEvent, IntermediateSecuritiesDistributionEvent, OptionExercisePhysicalEvent, OptionExerciseCashEvent, ProtectionPayoutCashFlowEvent, TermDepositInterestEvent, TermDepositPrincipalEvent, EarlyRedemptionEvent, FutureMarkToMarketEvent, AdjustGlobalCommitmentEvent, ContractInitialisationEvent, DrawdownEvent, LoanInterestRepaymentEvent, UpdateDepositAmountEvent, LoanPrincipalRepaymentEvent, DepositInterestPaymentEvent, DepositCloseEvent, LoanFacilityContractRolloverEvent, RepurchaseOfferEvent, RepoPartialClosureEvent, RepoCashFlowEvent, FlexibleRepoInterestPaymentEvent, FlexibleRepoCashFlowEvent, FlexibleRepoCollateralEvent, ConversionEvent, FlexibleRepoPartialClosureEvent, FlexibleRepoFullClosureEvent, CapletFloorletCashFlowEvent, EarlyCloseOutEvent, DepositRollEvent, ConsentEvent, DrawingEvent, CapitalGainsDistributionEvent, ExchangeOfferEvent, DutchAuctionEvent, WorthlessEvent, PutRedemptionEvent, LoanFacilityDelayedCompensationPaymentEvent, InterestPaymentEvent, PriorityIssueEvent, ClassActionEvent, BankruptcyEvent, LiquidationPaymentEvent, PartialDefeasanceEvent, SecurityWriteOffEvent, WarrantsExerciseEvent, PariPassuEvent, ChangeEvent, PikBondCouponEvent, PikBondCashCouponEvent, PikBondInterestCapitalisationEvent, PikBondPrincipalEvent, DelistingEvent, PikBondInterestEvent, CommodityForwardCashSettlementEvent, PaymentInKindEvent, CommodityForwardPhysicalSettlementEvent, CancelSwapEvent, BondOptionTerminationEvent, TerminationEvent, CommodityCalendarSwapCashFlowEvent, DepositSweepEvent, BondForwardCashSettlementEvent, BondForwardTerminationEvent, AmendCommitmentEvent, CapitalCallEvent, FundDistributionEvent, NavReportEvent, DividendSuspensionEvent, LoanInterestCapitalisationEvent, TotalReturnSwapCashFlowEvent, GlobalLoanFacilityReinitialisationEvent, InvestorLoanFacilityReinitialisationEvent, CapitalCallReceiptEvent, RecallableCapitalExpiryEvent, CapitalInterestTransferEvent, FacilityDrawEvent, FacilityRepaymentEvent, FacilityInterestEvent, FacilityCommitmentFeeEvent, InstalmentCallEvent, DepositInterestCapitalisationEvent, PartialRedemptionWithoutReductionOfNominalValueEvent, StripBondCashflowEvent, CapitalisationEvent, SharesPremiumDividendEvent, CashDistributionFromNonEligibleSecuritiesSalesEvent, InflationIndexationEvent, InterestPaymentWithPrincipalEvent, IncreaseInValueEvent, FlexibleRepoCollateralSubstitutionEvent, DecreaseInValueEvent, OddLotSalePurchaseEvent, FullCallEvent, PartialCallEvent, CashOnAccountEvent, InformationNoticeEvent, MbsMaturityEvent. | 
**PaymentDate** | **DateTimeOffset** | Payment date of the event.  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] 
**MarketDeadlineDate** | **DateTimeOffset** | Date set by the issuer or by an agent of the issuer as the latest date to respond to the offer. Must be before or equal to the PaymentDate.  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] 
**RepurchaseQuantity** | **decimal?** | Optional.  The quantity of the security that the offer announces across all holders.  It does not scale the booking of a holder, which follows the units that the holder instructed.  If not set, nothing is booked for a holding with no election instruction, under any election. | [optional] 
**CashOfferElections** | [**List&lt;CashOfferElection&gt;**](CashOfferElection.md) | List of possible CashOfferElections for this event.    - The event requires at least one election of any type.    - Any number of CashOfferElections may be supplied.    - At most one election on the event may be the default, and at most one may be chosen. | 
**LapseElections** | [**List&lt;LapseElection&gt;**](LapseElection.md) | List of possible LapseElections for this event. Allows the user to opt out of the offer.    - The event requires at least one election of any type.    - Any number of LapseElections may be supplied.    - At most one election on the event may be the default, and at most one may be chosen. | 
**TenderOfferElections** | [**List&lt;TenderOfferElection&gt;**](TenderOfferElection.md) | List of possible TenderOfferElections for this event.    - The event requires at least one election of any type.    - Any number of TenderOfferElections may be supplied.    - At most one election on the event may be the default, and at most one may be chosen. | 
**ProrationRate** | **decimal** | The share of the units each holder instructed that the offeror accepts.  Defaults to 1 if not set. Must be greater than 0 and less than or equal to 1.  An entry in ElectionProrationRates replaces it for that election. | [optional] [default to 1D]
**ResponseDeadlineDate** | **DateTimeOffset?** | Date set by the account servicer as the latest date to respond to the offer.  Optional. If set, must be before or equal to MarketDeadlineDate.  Defaults to MarketDeadlineDate if not set. | [optional] 
**EarlyResponseDeadline** | **DateTimeOffset?** | Optional CTEN early-tender deadline. If set, must be on or before ResponseDeadlineDate.  Used for bond tender offers where early tenders attract a premium. | [optional] 
**MinPieceSize** | **decimal?** | Bond-specific minimum instructable face amount. Optional.  Must be strictly positive when set. | [optional] 
**MinIncrement** | **decimal?** | Bond-specific increment above MinPieceSize. Optional.  When set, MinPieceSize must also be set. Must be strictly positive. | [optional] 
**AccruedInterestPerUnit** | **decimal?** | Optional per-unit accrued interest on the accepted face amount, from the last coupon date  up to (but excluding) PaymentDate. Bond-like instruments only. If left empty,  resolves it internally at event time from the bond&#39;s coupon schedule and market data. | [optional] 
**ConsentAndTenderElections** | [**List&lt;ConsentAndTenderElection&gt;**](ConsentAndTenderElection.md) | List of possible consent-and-tender elections for this event (CTEN) — tender the holding and grant consent together.    - The event requires at least one election of any type.    - Any number of ConsentAndTenderElections may be supplied.    - At most one election on the event may be the default, and at most one may be chosen. | [optional] 
**ConsentGrantedElections** | [**List&lt;ConsentGrantedElection&gt;**](ConsentGrantedElection.md) | List of possible consent-granted elections for this event (CONY) — vote in favour, optionally attracting a consent fee.    - The event requires at least one election of any type.    - Any number of ConsentGrantedElections may be supplied.    - At most one election on the event may be the default, and at most one may be chosen. | [optional] 
**ConsentDeniedElections** | [**List&lt;ConsentDeniedElection&gt;**](ConsentDeniedElection.md) | List of possible consent-denied elections for this event (CONN) — vote against the proposal.    - The event requires at least one election of any type.    - Any number of ConsentDeniedElections may be supplied.    - At most one election on the event may be the default, and at most one may be chosen. | [optional] 
**AbstainElections** | [**List&lt;AbstainElection&gt;**](AbstainElection.md) | List of possible abstain elections for this event (ABST) — decline to vote on the consent.    - The event requires at least one election of any type.    - Any number of AbstainElections may be supplied.    - At most one election on the event may be the default, and at most one may be chosen. | [optional] 
**UnknownProceedsElections** | [**List&lt;UnknownProceedsElection&gt;**](UnknownProceedsElection.md) | List of possible unknown-proceeds elections for this event (UNKNOWN) — the outturn is not yet known.    - The event requires at least one election of any type.    - Any number of UnknownProceedsElections may be supplied.    - At most one election on the event may be the default, and at most one may be chosen. | [optional] 
**SecurityOfferElections** | [**List&lt;SecurityOfferElection&gt;**](SecurityOfferElection.md) | List of possible security-offer elections for this event (SECU). The accepted units are paid out  in securities rather than cash.    - The event requires at least one election of any type.    - Any number of SecurityOfferElections may be supplied.    - At most one election on the event may be the default, and at most one may be chosen.    - NewInstrument is required on the event when any of these is present. | [optional] 
**CashAndSecurityOfferElections** | [**List&lt;CashAndSecurityOfferElection&gt;**](CashAndSecurityOfferElection.md) | List of possible cash-and-security-offer elections for this event (CASE). The accepted units are  paid out as a mix of cash and securities, with CostFactor splitting the book cost between them.    - The event requires at least one election of any type.    - Any number of CashAndSecurityOfferElections may be supplied.    - At most one election on the event may be the default, and at most one may be chosen.    - NewInstrument is required on the event when any of these is present. | [optional] 
**NewInstrument** | [**NewInstrument**](NewInstrument.md) |  | [optional] 
**FractionalUnitsCashPrice** | **decimal?** | The cash price per unit paid in lieu of a fractional securities entitlement. SECU and CASE only. | [optional] 
**FractionalUnitsCashCurrency** | **string** | The currency of the cash paid in lieu of fractionalUnits. | [optional] 
**FractionalUnitsRoundingConvention** | **string** | The convention used to round the fractional units entitlement. Defaults to Floor. Available values: Floor, Ceiling, RoundHalfUp, RoundHalfDown, RoundToDecimalPlaces, BuyUp, BankerRounding. | [optional] 
**FractionalUnitsDecimalPlaces** | **int?** | The number of decimal places to round to when FractionalUnitsRoundingConvention is RoundToDecimalPlaces. | [optional] 
**ElectionProrationRates** | [**List&lt;ElectionProrationRate&gt;**](ElectionProrationRate.md) | Optional proration rates per election, keyed by election key. An entry replaces ProrationRate for that  election. An election without an entry uses ProrationRate. Each key must name a CashOffer, TenderOffer,  ConsentAndTender, SecurityOffer or CashAndSecurityOffer election of this event, one time, with a rate  that is greater than 0 and less than or equal to 1. | [optional] 
**AcceptedQuantityRounding** | **string** | How the accepted quantity is placed on the tradable lot that MinPieceSize and MinIncrement set. RoundDown  rounds it down to the lot, or to a whole unit when no lot size is given, and the remainder stays in the  holding. CashInLieu accepts the unrounded quantity. When omitted, a quantity that is off the lot, or below  MinPieceSize, accepts nothing. Available values: RoundDown, CashInLieu. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

List<CashOfferElection> cashOfferElections = new List<CashOfferElection>();
List<LapseElection> lapseElections = new List<LapseElection>();
List<TenderOfferElection> tenderOfferElections = new List<TenderOfferElection>();decimal? prorationRate = "example prorationRate";
List<ConsentAndTenderElection> consentAndTenderElections = new List<ConsentAndTenderElection>();
List<ConsentGrantedElection> consentGrantedElections = new List<ConsentGrantedElection>();
List<ConsentDeniedElection> consentDeniedElections = new List<ConsentDeniedElection>();
List<AbstainElection> abstainElections = new List<AbstainElection>();
List<UnknownProceedsElection> unknownProceedsElections = new List<UnknownProceedsElection>();
List<SecurityOfferElection> securityOfferElections = new List<SecurityOfferElection>();
List<CashAndSecurityOfferElection> cashAndSecurityOfferElections = new List<CashAndSecurityOfferElection>();
NewInstrument? newInstrument = new NewInstrument();

string fractionalUnitsCashCurrency = "example fractionalUnitsCashCurrency";
string fractionalUnitsRoundingConvention = "example fractionalUnitsRoundingConvention";
List<ElectionProrationRate> electionProrationRates = new List<ElectionProrationRate>();
string acceptedQuantityRounding = "example acceptedQuantityRounding";

RepurchaseOfferEvent repurchaseOfferEventInstance = new RepurchaseOfferEvent(
    paymentDate: paymentDate,
    marketDeadlineDate: marketDeadlineDate,
    repurchaseQuantity: repurchaseQuantity,
    cashOfferElections: cashOfferElections,
    lapseElections: lapseElections,
    tenderOfferElections: tenderOfferElections,
    prorationRate: prorationRate,
    responseDeadlineDate: responseDeadlineDate,
    earlyResponseDeadline: earlyResponseDeadline,
    minPieceSize: minPieceSize,
    minIncrement: minIncrement,
    accruedInterestPerUnit: accruedInterestPerUnit,
    consentAndTenderElections: consentAndTenderElections,
    consentGrantedElections: consentGrantedElections,
    consentDeniedElections: consentDeniedElections,
    abstainElections: abstainElections,
    unknownProceedsElections: unknownProceedsElections,
    securityOfferElections: securityOfferElections,
    cashAndSecurityOfferElections: cashAndSecurityOfferElections,
    newInstrument: newInstrument,
    fractionalUnitsCashPrice: fractionalUnitsCashPrice,
    fractionalUnitsCashCurrency: fractionalUnitsCashCurrency,
    fractionalUnitsRoundingConvention: fractionalUnitsRoundingConvention,
    fractionalUnitsDecimalPlaces: fractionalUnitsDecimalPlaces,
    electionProrationRates: electionProrationRates,
    acceptedQuantityRounding: acceptedQuantityRounding);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.PricingMethodologyAudit
The working behind a share class's dealing price: the net cashflow it was decided on, the spread applied and  what the methodology alone proposed, with how any Market swing triggers were evaluated.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NetCashflow** | **decimal** | The fund&#39;s net dealing cashflow for the valuation point, in the fund currency. An inflow is positive and an outflow negative. | 
**NetCashflowPctOfNav** | **decimal?** | The net cashflow as a percentage of the previous valuation point&#39;s NAV. Absent when there is no previous NAV to measure it against. | [optional] 
**SpreadsApplied** | [**SwingSpreadApplied**](SwingSpreadApplied.md) |  | [optional] 
**EngineProposal** | [**PricingMethodologyEngineProposal**](PricingMethodologyEngineProposal.md) |  | 
**Override** | [**PricingMethodologyOverride**](PricingMethodologyOverride.md) |  | [optional] 
**InflowTrigger** | [**SwingTriggerEvaluation**](SwingTriggerEvaluation.md) |  | [optional] 
**OutflowTrigger** | [**SwingTriggerEvaluation**](SwingTriggerEvaluation.md) |  | [optional] 
**DealingFlows** | [**DealingFlowSummary**](DealingFlowSummary.md) |  | [optional] 
**EstimateValuation** | [**EstimateValuation**](EstimateValuation.md) |  | [optional] 
**ApprovalStatus** | **string** | Where a manually approved swing decision stands. Pending until a manager approves or overrides the engine&#39;s proposal, or when the proposal has changed since the decision was taken; Approved when the decision equals the proposal; Overridden when it differs. Under an Instructed swing policy, Pending until an instruction is recorded and Instructed once it is. Absent when the swing policy approves automatically. | [optional] 
**DealingLinesNotValued** | [**List&lt;DealingLineNotValued&gt;**](DealingLineNotValued.md) | The dealing lines read for the swing decision that could not be valued into the share class currency: an amount in a currency that is neither the fund&#39;s nor any share class&#39;s, or a weight-only line. While any are present and no pricingMethodologyOverride has been submitted, no swing decision is taken, the dealing price is absent and the valuation point cannot be finalised; under an override the override&#39;s price stands and the lines remain listed here. Under an Instructed swing policy the lines are listed for information and withhold nothing, as no decision is taken from the net cashflow they are missing from. Absent when every line was valued or the methodology does not swing. | [optional] 
**Completeness** | [**DealingBookCompleteness**](DealingBookCompleteness.md) |  | [optional] 
**DilutionOfNav** | [**DilutionOfNavMeasurement**](DilutionOfNavMeasurement.md) |  | [optional] 
**DecisionBasis** | **string** | Instructed when the fund&#39;s swing policy is instructed, so the engine made no proposal and the dealing price moves only on a manager&#39;s instruction. Absent when the engine decides by the fund&#39;s rules. | [optional] 
**SideHoldingsNotPriced** | [**List&lt;SideHoldingNotPriced&gt;**](SideHoldingNotPriced.md) | The holdings the bid or offer side could not price, for each side the NAV type&#39;s recipe has its own market rules for. One unpriced holding leaves that side&#39;s price absent for every share class, so each entry names the holding, its units, the side, the recipe rules it was looked for in and the market data that was missing. A short position, which leaves both sides unpublished, is listed too. Absent when every holding was priced on both sides. | [optional] 
**SideHoldingsReadAtMid** | [**List&lt;SideHoldingReadAtMid&gt;**](SideHoldingReadAtMid.md) | The holdings whose own price the bid or offer side read at mid or derived from mid, for each side the NAV type&#39;s recipe has its own market rules for: the side&#39;s missing price policy took the mid price, a rule in the side&#39;s market rules itself reads the mid field, or a Spread rule derived the price from mid. Curves, volatility surfaces and yield quotes read at mid are listed in sideMarketDataReadAtMid, not here. Absent when no holding&#39;s price on a side was the mid price or derived from it. | [optional] 
**SideMarketDataReadAtMid** | [**List&lt;SideMarketDataReadAtMid&gt;**](SideMarketDataReadAtMid.md) | The curves, volatility surfaces and yield or rate quotes the bid or offer side read at their mid values, for each side the NAV type&#39;s recipe has its own market rules for. Each is listed once for the side, with how many holdings depend on it, however many those are. A holding that depends on one is valued on that side with mid market data behind its price, so its value there is not wholly a side value. Absent when neither side read any at mid. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;
decimal netCashflow = "netCashflow";

SwingSpreadApplied? spreadsApplied = new SwingSpreadApplied();

PricingMethodologyEngineProposal engineProposal = new PricingMethodologyEngineProposal();
PricingMethodologyOverride? override = new PricingMethodologyOverride();

SwingTriggerEvaluation? inflowTrigger = new SwingTriggerEvaluation();

SwingTriggerEvaluation? outflowTrigger = new SwingTriggerEvaluation();

DealingFlowSummary? dealingFlows = new DealingFlowSummary();

EstimateValuation? estimateValuation = new EstimateValuation();

string approvalStatus = "example approvalStatus";
List<DealingLineNotValued> dealingLinesNotValued = new List<DealingLineNotValued>();
DealingBookCompleteness? completeness = new DealingBookCompleteness();

DilutionOfNavMeasurement? dilutionOfNav = new DilutionOfNavMeasurement();

string decisionBasis = "example decisionBasis";
List<SideHoldingNotPriced> sideHoldingsNotPriced = new List<SideHoldingNotPriced>();
List<SideHoldingReadAtMid> sideHoldingsReadAtMid = new List<SideHoldingReadAtMid>();
List<SideMarketDataReadAtMid> sideMarketDataReadAtMid = new List<SideMarketDataReadAtMid>();

PricingMethodologyAudit pricingMethodologyAuditInstance = new PricingMethodologyAudit(
    netCashflow: netCashflow,
    netCashflowPctOfNav: netCashflowPctOfNav,
    spreadsApplied: spreadsApplied,
    engineProposal: engineProposal,
    override: override,
    inflowTrigger: inflowTrigger,
    outflowTrigger: outflowTrigger,
    dealingFlows: dealingFlows,
    estimateValuation: estimateValuation,
    approvalStatus: approvalStatus,
    dealingLinesNotValued: dealingLinesNotValued,
    completeness: completeness,
    dilutionOfNav: dilutionOfNav,
    decisionBasis: decisionBasis,
    sideHoldingsNotPriced: sideHoldingsNotPriced,
    sideHoldingsReadAtMid: sideHoldingsReadAtMid,
    sideMarketDataReadAtMid: sideMarketDataReadAtMid);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

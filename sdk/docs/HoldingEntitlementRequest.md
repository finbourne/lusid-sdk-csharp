# Lusid.Sdk.Model.HoldingEntitlementRequest
The request to create or update a holding entitlement.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**HoldingEntitlementId** | **string** | The unique identifier of the entitlement within the portfolio. It is included in the identifiers of the transactions the entitlement produces and must not contain &#39;-&#39; | 
**HoldingId** | **long?** | The id of the holding the entitlement is for, as the holdings endpoints report it. Give either this or the Currency and SubHoldingKeys of the holding, and not both. LUSID does not check that the portfolio has the holding: an entitlement for an id that names no holding is stored and books nothing | [optional] 
**InstrumentScope** | **string** | The scope of the holding&#39;s instrument | 
**InstrumentId** | **string** | The LUSID instrument identifier of the holding&#39;s instrument | 
**ExDate** | **DateTimeOffset** | The date the entitlement is booked at. Must be in UTC | 
**PaymentDate** | **DateTimeOffset** | The date the entitlement&#39;s transactions settle. Must be in UTC and not before the ex date | 
**AnnouncementDate** | **DateTimeOffset?** | The date the corporate action was announced. Optional; must be in UTC and not after the ex date | [optional] 
**RecordDate** | **DateTimeOffset?** | The date on which holders are recorded as entitled. Optional; must be in UTC and not after the payment date | [optional] 
**Description** | **string** | A description of the entitlement | [optional] 
**ParentUnitsRetained** | **decimal?** | The units of the parent holding that the holder keeps. The remainder of the holding leaves the parent. Cannot be given with ParentUnitsDelivered | [optional] 
**ParentUnitsDelivered** | **decimal?** | The units of the parent holding that leave it. The alternative to ParentUnitsRetained. Where neither is given, no units leave the parent | [optional] 
**ParentCostAdjustment** | **decimal?** | A signed adjustment to the parent holding&#39;s cost, apportioned across its tax lots. Used where cost moves with no child position and no cash | [optional] 
**ParentLotSelection** | **string** | How the parent&#39;s units leave its tax lots when they are realised. ProRata takes units from every lot in proportion to its units. PortfolioSalesRule takes them by the portfolio&#39;s accounting method. A departure at book value is always pro rata. Where PortfolioSalesRule is given with a leg that realises at an amount and a relief of the parent&#39;s cost, through a carried cost fraction or a parent cost adjustment, no transactions are booked for a holding whose lots carry their cost at different rates to the portfolio currency. The default is ProRata. Available values: ProRata, PortfolioSalesRule. | [optional] 
**ChildLotTreatment** | **string** | The tax lots of a position that carries the parent&#39;s cost, from a CarryCost or ReceiveAndSell leg. RetainLots gives one lot for each parent lot, with that lot&#39;s purchase date. NewLot gives one lot with the ex date as its purchase date. The default is RetainLots. A ParentLotSelection of PortfolioSalesRule requires NewLot. Available values: RetainLots, NewLot. | [optional] 
**CapitalAdjustmentSpread** | **string** | How a return of capital and income reclassified as capital are spread across the parent&#39;s tax lots. ByCost spreads by each lot&#39;s cost, and ByUnits by each lot&#39;s units. The default is ByCost. Available values: ByCost, ByUnits. | [optional] 
**TransactionProperties** | [**Dictionary&lt;string, PerpetualProperty&gt;**](PerpetualProperty.md) | The transaction properties to set on every transaction the entitlement books, at most 100. Each must be in the Transaction domain. A value given here replaces the value the transaction template gives for the same property, and a leg&#39;s value replaces it on the transactions of that leg. A property that is a sub-holding key of the portfolio cannot be given | [optional] 
**Legs** | [**List&lt;EntitlementLegRequest&gt;**](EntitlementLegRequest.md) | The child positions and cash movements the corporate action produces for this holding, at most 100. May be empty where the entitlement only adjusts the parent&#39;s cost | [optional] 
**SubHoldingKeys** | [**Dictionary&lt;string, PerpetualProperty&gt;**](PerpetualProperty.md) | The value of each sub-holding key of the portfolio for the holding the entitlement is for, identified by a key in the format {domain}/{scope}/{code}, for example &#39;Transaction/strategies/quantsignal&#39;, in the same form as the sub-holding keys of a holding adjustment. A value must be given for every sub-holding key of the portfolio and for no other property; for a portfolio with no sub-holding keys, give none. The value must be a label or a number, written as the transactions of the holding state it. A holding whose transactions leave a sub-holding key unset cannot be named this way. Not allowed with a HoldingId. LUSID does not check that the portfolio has the holding: an entitlement for a holding that does not exist is stored and books nothing | [optional] 
**Currency** | **string** | The currency of the holding the entitlement is for, as an upper case ISO 4217 code such as USD. Required where no HoldingId is given, and not allowed with one. Together with the instrument and the SubHoldingKeys it names the holding. LUSID does not check that the portfolio has the holding: an entitlement for a holding that does not exist is stored and books nothing | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string holdingEntitlementId = "holdingEntitlementId";
string instrumentScope = "instrumentScope";
string instrumentId = "instrumentId";
string description = "example description";
string parentLotSelection = "example parentLotSelection";
string childLotTreatment = "example childLotTreatment";
string capitalAdjustmentSpread = "example capitalAdjustmentSpread";
Dictionary<string, PerpetualProperty> transactionProperties = new Dictionary<string, PerpetualProperty>();
List<EntitlementLegRequest> legs = new List<EntitlementLegRequest>();
Dictionary<string, PerpetualProperty> subHoldingKeys = new Dictionary<string, PerpetualProperty>();
string currency = "example currency";

HoldingEntitlementRequest holdingEntitlementRequestInstance = new HoldingEntitlementRequest(
    holdingEntitlementId: holdingEntitlementId,
    holdingId: holdingId,
    instrumentScope: instrumentScope,
    instrumentId: instrumentId,
    exDate: exDate,
    paymentDate: paymentDate,
    announcementDate: announcementDate,
    recordDate: recordDate,
    description: description,
    parentUnitsRetained: parentUnitsRetained,
    parentUnitsDelivered: parentUnitsDelivered,
    parentCostAdjustment: parentCostAdjustment,
    parentLotSelection: parentLotSelection,
    childLotTreatment: childLotTreatment,
    capitalAdjustmentSpread: capitalAdjustmentSpread,
    transactionProperties: transactionProperties,
    legs: legs,
    subHoldingKeys: subHoldingKeys,
    currency: currency);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

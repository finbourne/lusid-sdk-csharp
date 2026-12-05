# Lusid.Sdk.Model.AllocationMapResolveRequest
A dry run of an Allocation Map: the event to share, and the basis values to share it by.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EventType** | **string** | The kind of allocation event to resolve: CapitalCall, Distribution, FeeExpense or ValuationMove. The map must define a basis for it. Available values: CapitalCall, Distribution, FeeExpense, ValuationMove, Commitment, Equalisation, RecallExpiry, Transfer, Default, DealFunding, PartnerReallocation. | 
**Amount** | **decimal** | The amount of the event to share between the participants, in the event currency. | 
**Currency** | **string** | The currency of the amount. | 
**BasisValues** | [**List&lt;AllocationMapBasisValue&gt;**](AllocationMapBasisValue.md) | The basis value of investor records the map weights. Optional for a register-backed basis such as Committed or PaidIn, where the members&#39; registers are read when none are supplied. Supplied values override the register value of the investor records they name rather than defining who takes part: every other open line on the map&#39;s members still takes part at its register value, so to leave an investor record out, exclude it on the map. Required for a ValueWeighted or PropertyWeighted basis. Not needed for a FixedPercentage basis. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string eventType = "eventType";decimal amount = "amount";

string currency = "currency";
List<AllocationMapBasisValue> basisValues = new List<AllocationMapBasisValue>();

AllocationMapResolveRequest allocationMapResolveRequestInstance = new AllocationMapResolveRequest(
    eventType: eventType,
    amount: amount,
    currency: currency,
    basisValues: basisValues);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.CollateralSubstitution
A swap of collateral already posted for cheaper free collateral under one margin item: what to take back and what  to post in its place, with the daily cost before and after. Delivery never covers less than the recall. An item  the pass found no swap for is listed with the reason. Amounts are in the agreement's base currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RunId** | **string** | The run whose allocation pass made the substitution. Filterable. | 
**Outcome** | **string** | What the pass found: Swapped, NoPostedCollateral, NoFreeInventory, NoCheaperCollateral or BelowMinimum. Filterable. | 
**InventorySource** | **string** | Where the holdings were read from: RunStore for the proposal the run made. | 
**AsAt** | **DateTimeOffset** | The asAt the holdings and terms were read at. | 
**AgreementId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**Item** | **string** | The margin item the collateral is posted against. Filterable. | [optional] 
**Counterparty** | [**CounterpartyIdentifier**](CounterpartyIdentifier.md) |  | [optional] 
**BusinessDate** | **DateTimeOffset?** | The business date of the item&#39;s call, which a transaction for a line trades on. | [optional] 
**MarginAccount** | **string** | The code of the custodian account the item names for collateral we post, which a recall moves assets out of and a delivery moves them into. Null when the item names none. | [optional] 
**BaseCurrency** | **string** | The agreement&#39;s base currency, which every amount is in. | 
**SubstitutedValue** | **decimal** | The collateral value taken back, which the delivery replaces. Filterable. | 
**CarryBeforePerDay** | **decimal** | What the collateral posted under the item costs the fund a day before the swap, in the base currency. Filterable. | 
**CarryAfterPerDay** | **decimal** | What the collateral posted under the item costs a day after the swap, in the base currency. Filterable. | 
**SavingPerDay** | **decimal** | What the swap saves a day: the carry before less the carry after. Zero when there is no swap. Filterable. | 
**Recall** | [**List&lt;CollateralAllocationLine&gt;**](CollateralAllocationLine.md) | The posted assets to take back from the margin account, dearest first. | 
**Deliver** | [**List&lt;CollateralAllocationLine&gt;**](CollateralAllocationLine.md) | The free assets to post in their place, cheapest first. Together they cover at least the value recalled. | 
**PostedExcluded** | [**List&lt;CollateralAllocationLine&gt;**](CollateralAllocationLine.md) | Posted assets the swap could not consider, each with the constraint it failed. | 

```csharp
using Lusid.Sdk.Model;
using System;

string runId = "runId";
string outcome = "outcome";
string inventorySource = "inventorySource";
ResourceId? agreementId = new ResourceId();

string item = "example item";
CounterpartyIdentifier? counterparty = new CounterpartyIdentifier();

string marginAccount = "example marginAccount";
string baseCurrency = "baseCurrency";decimal substitutedValue = "substitutedValue";
decimal carryBeforePerDay = "carryBeforePerDay";
decimal carryAfterPerDay = "carryAfterPerDay";
decimal savingPerDay = "savingPerDay";

List<CollateralAllocationLine> recall = new List<CollateralAllocationLine>();
List<CollateralAllocationLine> deliver = new List<CollateralAllocationLine>();
List<CollateralAllocationLine> postedExcluded = new List<CollateralAllocationLine>();

CollateralSubstitution collateralSubstitutionInstance = new CollateralSubstitution(
    runId: runId,
    outcome: outcome,
    inventorySource: inventorySource,
    asAt: asAt,
    agreementId: agreementId,
    item: item,
    counterparty: counterparty,
    businessDate: businessDate,
    marginAccount: marginAccount,
    baseCurrency: baseCurrency,
    substitutedValue: substitutedValue,
    carryBeforePerDay: carryBeforePerDay,
    carryAfterPerDay: carryAfterPerDay,
    savingPerDay: savingPerDay,
    recall: recall,
    deliver: deliver,
    postedExcluded: postedExcluded);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

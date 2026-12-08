# Lusid.Sdk.Model.WithholdingTaxClaim

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClaimId** | **string** | The id of the claim: the id of the dividend transaction that created it. A dividend with more than one reclaim leg has one claim for each sub-holding key. | 
**PortfolioId** | [**ResourceId**](ResourceId.md) |  | 
**FundId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**LusidInstrumentId** | **string** | The LUSID instrument id of the instrument that paid the dividend. | 
**SubHoldingKeys** | [**Dictionary&lt;string, PerpetualProperty&gt;**](PerpetualProperty.md) | The sub-holding keys of the claim. | [optional] 
**Currency** | **string** | The currency of the claim. | 
**ClaimAmount** | **decimal** | The amount of tax to reclaim, in the claim currency. | 
**BaseCurrency** | **string** | The base currency of the portfolio. | 
**BaseAmountAtCreation** | **decimal?** | The claim amount in the base currency, at the exchange rate of the dividend&#39;s trade date. Null when the dividend recorded no rate. | [optional] 
**BaseOutstandingAtCreation** | **decimal?** | The amount still owed in the base currency, at the exchange rate of the dividend&#39;s trade date. Null when the dividend recorded no rate. | [optional] 
**TradeDate** | **DateTimeOffset** | The trade date of the dividend that created the claim. | 
**PayDate** | **DateTimeOffset** | The datetime at which the claim falls due: the contractual settlement date of its reclaim leg. | 
**Status** | **string** | The status of the claim. Available values: Open, PartiallyReceived, FullyReceived, WrittenOff. | 
**Received** | **decimal** | The amount received in cash, in the claim currency. | 
**WrittenOff** | **decimal** | The amount written off, in the claim currency. | 
**Outstanding** | **decimal** | The amount still owed, in the claim currency. | 
**AgeInDays** | **int** | The age of the claim in whole days, from its pay date to the effective datetime of the query. It is negative before the pay date. | 
**InstructionIds** | **List&lt;string&gt;** | The ids of the settlement instructions that settled or wrote off the claim, in settlement date order. | 
**CorrectedUpBy** | **decimal?** | The amount by which a correction raised the claim after a write-off that states the claim amount at booking, in the claim currency. Null when no such write-off shows a rise that the claim still owes. | [optional] 
**Held** | **decimal** | The cash that the claim holds beyond its amount, in the claim currency, with the sign of the claim amount. Zero when it holds none. | [optional] 
**OverreceivedBy** | **decimal?** | The part of the held cash that a correction caused, in the claim currency, with the sign of the claim amount: the amount by which the claim is now below the claim amount at booking that a receipt states, up to the held cash. It has no value when no correction caused held cash. | [optional] 
**Windfall** | **decimal** | The held cash that confirmations took as windfall, in the claim currency, with the sign of the claim amount. Zero when none is confirmed. | [optional] 
**TaxMarket** | **string** | The tax market of the claim: the country of the instrument that paid the dividend, as the withholding tax calculation read it. Null when it read none. | [optional] 
**Deadline** | **DateTimeOffset?** | The last day on which the claim is in time, at midnight UTC: the claim is in time for the whole of that UTC day. It comes from the claim deadline dataset of the withholding tax configuration of the portfolio, or of its fund when the portfolio has no withholding tax parameters of its own. Null when that configuration names no claim deadline dataset, or when no deadline applies to the claim. | [optional] 
**NoDeadlineReason** | **string** | Why a claim that still owes money has no deadline although its portfolio has a claim deadline dataset: NoDeadlineRow when no claim deadline was in force on the pay date for the tax market of the claim, or NoTaxMarket when the claim has no tax market. The rows of one claim id owe money together, so a row can show a reason when another row of its claim owes. Null for any other claim. Available values: NoDeadlineRow, NoTaxMarket. | [optional] 
**Flags** | **List&lt;string&gt;** | The reasons to look at the claim at the effective datetime of the list, in a fixed order: Expired when the claim still owes money after its deadline, NoDeadline when the claim still owes money and no claim deadline applies to it, CashHeld when a part of the claim holds cash beyond its amount, also when another part still owes money, Overreceived when a correction caused held cash, and CorrectedUp when a correction raised the claim after a write-off. A flag is for the whole claim, so every part of one dividend&#39;s claim shows the same flags. Empty when the claim has none. Available values: Expired, NoDeadline, CashHeld, Overreceived, CorrectedUp. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string claimId = "claimId";
ResourceId portfolioId = new ResourceId();
ResourceId? fundId = new ResourceId();

string lusidInstrumentId = "lusidInstrumentId";
Dictionary<string, PerpetualProperty> subHoldingKeys = new Dictionary<string, PerpetualProperty>();
string currency = "currency";decimal claimAmount = "claimAmount";

string baseCurrency = "baseCurrency";
string status = "status";decimal received = "received";
decimal writtenOff = "writtenOff";
decimal outstanding = "outstanding";

List<string> instructionIds = new List<string>();decimal? held = "example held";decimal? windfall = "example windfall";
string taxMarket = "example taxMarket";
string noDeadlineReason = "example noDeadlineReason";
List<string> flags = new List<string>();

WithholdingTaxClaim withholdingTaxClaimInstance = new WithholdingTaxClaim(
    claimId: claimId,
    portfolioId: portfolioId,
    fundId: fundId,
    lusidInstrumentId: lusidInstrumentId,
    subHoldingKeys: subHoldingKeys,
    currency: currency,
    claimAmount: claimAmount,
    baseCurrency: baseCurrency,
    baseAmountAtCreation: baseAmountAtCreation,
    baseOutstandingAtCreation: baseOutstandingAtCreation,
    tradeDate: tradeDate,
    payDate: payDate,
    status: status,
    received: received,
    writtenOff: writtenOff,
    outstanding: outstanding,
    ageInDays: ageInDays,
    instructionIds: instructionIds,
    correctedUpBy: correctedUpBy,
    held: held,
    overreceivedBy: overreceivedBy,
    windfall: windfall,
    taxMarket: taxMarket,
    deadline: deadline,
    noDeadlineReason: noDeadlineReason,
    flags: flags);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

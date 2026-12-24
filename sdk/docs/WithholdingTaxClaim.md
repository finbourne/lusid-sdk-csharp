# Lusid.Sdk.Model.WithholdingTaxClaim

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClaimId** | **string** | The id of the claim: the id of the instrument event that booked its dividends, or the id of the dividend transaction when the dividend is not from an event. The claims of one event that differ in custodian account, currency, pay date or direction have the same id. | 
**PortfolioId** | [**ResourceId**](ResourceId.md) |  | 
**FundId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**LusidInstrumentId** | **string** | The LUSID instrument id of the instrument that paid the dividend. | 
**CustodianAccountId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**Currency** | **string** | The currency of the claim. | 
**ClaimAmount** | **decimal** | The amount of tax to reclaim, in the claim currency: the total of the parts. | 
**BaseCurrency** | **string** | The base currency of the portfolio. | 
**BaseAmountAtCreation** | **decimal?** | The claim amount in the base currency, at the exchange rate of each dividend&#39;s trade date. Null when a dividend recorded no rate. | [optional] 
**BaseOutstandingAtCreation** | **decimal?** | The amount still owed in the base currency, at the exchange rate of each dividend&#39;s trade date. Null when a dividend recorded no rate. | [optional] 
**TradeDate** | **DateTimeOffset** | The trade date of the dividends that created the claim. The earliest one, if they differ. | 
**PayDate** | **DateTimeOffset** | The datetime at which the claim falls due: the contractual settlement date of its reclaim legs. | 
**Status** | **string** | The status of the claim, from the totals of its parts. Available values: Open, PartiallyReceived, FullyReceived, WrittenOff. | 
**Received** | **decimal** | The amount received in cash, in the claim currency: the total of the parts. | 
**WrittenOff** | **decimal** | The amount written off, in the claim currency: the total of the parts. | 
**Outstanding** | **decimal** | The amount still owed, in the claim currency: the total of the parts. | 
**AgeInDays** | **int** | The age of the claim in whole days, from its pay date to the effective datetime of the query. It is negative before the pay date. | 
**InstructionIds** | **List&lt;string&gt;** | The ids of the settlement instructions that settled or wrote off a part of the claim, once each, in settlement date order. | 
**Held** | **decimal** | The cash that the parts of the claim hold beyond their amounts, in the claim currency, with the sign of the claim amount: the total of the parts. Zero when they hold none. | [optional] 
**Windfall** | **decimal** | The held cash that confirmations took as windfall, in the claim currency, with the sign of the claim amount: the total of the parts. Zero when none is confirmed. | [optional] 
**TaxMarket** | **string** | The tax market of the claim: the country of the instrument that paid the dividend, as the withholding tax calculation read it. Null when it read none, or when it read different ones for the dividends of the claim. | [optional] 
**Deadline** | **DateTimeOffset?** | The last day on which the claim is in time, at midnight UTC: the claim is in time for the whole of that UTC day. It comes from the claim deadline dataset of the withholding tax configuration of the portfolio, or of its fund when the portfolio has no withholding tax parameters of its own. Null when that configuration names no claim deadline dataset, or when no deadline applies to the claim. | [optional] 
**NoDeadlineReason** | **string** | Why a claim that still owes money has no deadline although its portfolio has a claim deadline dataset: NoDeadlineRow when no claim deadline was in force on the pay date for the tax market of the claim, NoTaxMarket when the claim has no tax market, or TaxMarketsDiffer when its dividends read different tax markets. The parts of a claim owe money together. Null for any other claim. Available values: NoDeadlineRow, NoTaxMarket, TaxMarketsDiffer. | [optional] 
**Flags** | **List&lt;string&gt;** | The reasons to look at the claim at the effective datetime of the list, in a fixed order: Expired when the claim still owes money after its deadline, DeMinimis when the claim still owes money and its baseOutstandingAtCreation is at or below the de minimis cut-off that applies to it, NoDeadline when the claim still owes money and no claim deadline applies to it, CashHeld when a part of the claim holds cash beyond its amount, also when another part still owes money, Overreceived when a correction caused held cash, and CorrectedUp when a correction raised the claim after a write-off or a receipt. A flag is for the whole claim, also when only one part raises it. Empty when the claim has none. Available values: Expired, DeMinimis, NoDeadline, CashHeld, Overreceived, CorrectedUp. | [optional] 
**Parts** | [**List&lt;WithholdingTaxClaimPart&gt;**](WithholdingTaxClaimPart.md) | The parts of the claim: one for each dividend of the claim and each sub-holding key that the dividend booked a reclaim leg under. A claim has at least one part. | 
**FutureBookings** | [**List&lt;WithholdingTaxClaimFutureBooking&gt;**](WithholdingTaxClaimFutureBooking.md) | The receipts, write-offs and confirmations of held cash that are booked on the claim for a datetime after the effective datetime of the list, in date order. The list shows what is booked: the amounts and the status of the claim do not count them, and a booking is not shared over the parts. A booking that names an event shows on each claim of the event that it can settle, with its whole amount, so one booking can show on more than one claim. Empty when the claim has none. | 
**Instructions** | [**List&lt;WithholdingTaxClaimInstruction&gt;**](WithholdingTaxClaimInstruction.md) | The receipts, write-offs and confirmations of held cash that LUSID applied to the claim, and those that name the claim and that LUSID applied to no claim, dated up to the effective datetime of the list, in date order. Each one shows what LUSID did with it. Empty when the claim has none. | 
**CorrectedUpBy** | **decimal?** | The amount by which a correction raised the claim after a write-off or a receipt that covers all its parts, in the claim currency: the claim amount now, less the claim amount that LUSID recorded on that booking. The booking with the latest settlement date decides, so a later booking that records the corrected claim clears it. It shows while the claim owes money and owes no more than that rise. For a claim of one part it is the amount of the part. It has no value when no such booking shows a rise. | [optional] 
**OverreceivedBy** | **decimal?** | The part of the held cash of the claim that a correction caused, in the claim currency, with the sign of the claim amount: the amount by which the claim is now below the claim amount that LUSID recorded on a receipt that covers all its parts, up to the held cash. For a claim of one part it is the amount of the part. It has no value when no correction caused held cash. | [optional] 
**YearEnd** | [**WithholdingTaxClaimYearEnd**](WithholdingTaxClaimYearEnd.md) |  | [optional] 
**DeMinimisNotCheckedReason** | **string** | Why the list did not check whether a claim that still owes money is de minimis, although the withholding tax configuration of its portfolio names a de minimis cut-off dataset: NoAccess when the caller may not read that dataset or every row of it, TableNotUsable when the dataset cannot be used as a cut-off table, NoBaseAmount when the claim has no baseOutstandingAtCreation, or KeysDiffer when its dividends read different tax markets or instrument types. A claim that was not checked has no DeMinimis flag, and that does not mean it is not de minimis. Null for any other claim. Available values: NoAccess, TableNotUsable, NoBaseAmount, KeysDiffer. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string claimId = "claimId";
ResourceId portfolioId = new ResourceId();
ResourceId? fundId = new ResourceId();

string lusidInstrumentId = "lusidInstrumentId";
ResourceId? custodianAccountId = new ResourceId();

string currency = "currency";decimal claimAmount = "claimAmount";

string baseCurrency = "baseCurrency";
string status = "status";decimal received = "received";
decimal writtenOff = "writtenOff";
decimal outstanding = "outstanding";

List<string> instructionIds = new List<string>();decimal? held = "example held";decimal? windfall = "example windfall";
string taxMarket = "example taxMarket";
string noDeadlineReason = "example noDeadlineReason";
List<string> flags = new List<string>();
List<WithholdingTaxClaimPart> parts = new List<WithholdingTaxClaimPart>();
List<WithholdingTaxClaimFutureBooking> futureBookings = new List<WithholdingTaxClaimFutureBooking>();
List<WithholdingTaxClaimInstruction> instructions = new List<WithholdingTaxClaimInstruction>();
WithholdingTaxClaimYearEnd? yearEnd = new WithholdingTaxClaimYearEnd();

string deMinimisNotCheckedReason = "example deMinimisNotCheckedReason";

WithholdingTaxClaim withholdingTaxClaimInstance = new WithholdingTaxClaim(
    claimId: claimId,
    portfolioId: portfolioId,
    fundId: fundId,
    lusidInstrumentId: lusidInstrumentId,
    custodianAccountId: custodianAccountId,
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
    held: held,
    windfall: windfall,
    taxMarket: taxMarket,
    deadline: deadline,
    noDeadlineReason: noDeadlineReason,
    flags: flags,
    parts: parts,
    futureBookings: futureBookings,
    instructions: instructions,
    correctedUpBy: correctedUpBy,
    overreceivedBy: overreceivedBy,
    yearEnd: yearEnd,
    deMinimisNotCheckedReason: deMinimisNotCheckedReason);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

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
    windfall: windfall);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

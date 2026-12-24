# Lusid.Sdk.Model.WithholdingTaxClaimCorrections

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ClaimId** | **string** | The id of the claim: the id of the instrument event that booked its dividends, or the id of the dividend transaction when the dividend is not from an event. The claims of one event that differ in custodian account, currency, pay date or direction have the same id. | 
**LusidInstrumentId** | **string** | The LUSID instrument id of the instrument that paid the dividend. | 
**CustodianAccountId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**Currency** | **string** | The currency of the claim. | 
**PayDate** | **DateTimeOffset** | The datetime at which the claim falls due: the contractual settlement date of its reclaim legs. | 
**ClaimAmount** | **decimal** | The amount of tax to reclaim, in the claim currency: the total of the parts. | 
**Corrections** | [**List&lt;WithholdingTaxClaimInstructionCorrection&gt;**](WithholdingTaxClaimInstructionCorrection.md) | The changes that later writes made to the receipts, write-offs and confirmations of held cash of the claim, in the order they were entered. One write can give more than one correction. A deleted instruction stays here, with the type Deleted. When the request sets includeYearEnd, a booking that is late for the last year-end of the portfolio&#39;s fund is here too, with the type BookedAfterYearEnd. Empty when the claim has none. | 

```csharp
using Lusid.Sdk.Model;
using System;

string claimId = "claimId";
string lusidInstrumentId = "lusidInstrumentId";
ResourceId? custodianAccountId = new ResourceId();

string currency = "currency";decimal claimAmount = "claimAmount";

List<WithholdingTaxClaimInstructionCorrection> corrections = new List<WithholdingTaxClaimInstructionCorrection>();

WithholdingTaxClaimCorrections withholdingTaxClaimCorrectionsInstance = new WithholdingTaxClaimCorrections(
    claimId: claimId,
    lusidInstrumentId: lusidInstrumentId,
    custodianAccountId: custodianAccountId,
    currency: currency,
    payDate: payDate,
    claimAmount: claimAmount,
    corrections: corrections);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

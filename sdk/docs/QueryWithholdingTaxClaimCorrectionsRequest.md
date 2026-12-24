# Lusid.Sdk.Model.QueryWithholdingTaxClaimCorrectionsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PortfolioId** | [**ResourceId**](ResourceId.md) |  | 
**ClaimId** | **string** | The id of the claim: the id of the instrument event that booked its dividends, or the id of the dividend transaction when the dividend is not from an event. | 
**EffectiveAt** | [**DateTimeOrCutLabel**](DateTimeOrCutLabel.md) | The effective datetime or cut label at which to read the claim. The corrections are those of the instructions that are dated up to this datetime. Defaults to the current LUSID system datetime if not specified. | [optional] 
**IncludeYearEnd** | **bool** | Whether each correction says if it is since the last year-end of the portfolio&#39;s fund, and whether a booking that is late for that year-end is listed. It reads the year-end of the fund, so set it only when the answer is used. Defaults to false. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId portfolioId = new ResourceId();
string claimId = "claimId";
DateTimeOrCutLabel effectiveAt = "example effectiveAt";
bool includeYearEnd = //"True";

QueryWithholdingTaxClaimCorrectionsRequest queryWithholdingTaxClaimCorrectionsRequestInstance = new QueryWithholdingTaxClaimCorrectionsRequest(
    portfolioId: portfolioId,
    claimId: claimId,
    effectiveAt: effectiveAt,
    includeYearEnd: includeYearEnd);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

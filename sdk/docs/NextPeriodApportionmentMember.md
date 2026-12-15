# Lusid.Sdk.Model.NextPeriodApportionmentMember
One share class's factor, with the opening NAV and dealing it comes from where its method splits by them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ShareClassShortCode** | **string** | The short code of the share class. | 
**OpeningNav** | **decimal?** | The share class&#39;s NAV at the valuation point, which opens the next period. Absent where the method does not split by it. | [optional] 
**Dealing** | **decimal?** | The share class&#39;s net dealing booked in the next period when the factors were recalculated: subscriptions, redemptions, switches and distribution reinvestments. Absent where the method does not split by it. | [optional] 
**BaseValue** | **decimal?** | The value the factor is the share class&#39;s part of: for prior NAV plus dealing, the opening NAV plus the dealing. Absent for a method that sets the factor directly. | [optional] 
**Factor** | **decimal** | The share class&#39;s part of the next period&#39;s income for withholding tax. | 

```csharp
using Lusid.Sdk.Model;
using System;

string shareClassShortCode = "shareClassShortCode";decimal factor = "factor";


NextPeriodApportionmentMember nextPeriodApportionmentMemberInstance = new NextPeriodApportionmentMember(
    shareClassShortCode: shareClassShortCode,
    openingNav: openingNav,
    dealing: dealing,
    baseValue: baseValue,
    factor: factor);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

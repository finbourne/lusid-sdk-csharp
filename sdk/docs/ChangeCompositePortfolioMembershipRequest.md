# Lusid.Sdk.Model.ChangeCompositePortfolioMembershipRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PortfolioId** | [**ResourceId**](ResourceId.md) |  | 
**FromDate** | **DateTimeOffset?** | The effective date from which the constituent is a member of the composite portfolio. Defaults to the constituent&#39;s creation date. A date later than the constituent&#39;s creation date is accepted only when the constituent has every sub-holding key of the composite portfolio. The date must not be earlier than the end of an earlier membership of the same constituent. Must not be supplied together with ToDate. | [optional] 
**ToDate** | **DateTimeOffset?** | The effective date at which the constituent&#39;s open membership of the composite portfolio ends. When supplied, FromDate must not be supplied. The constituent is a member up to but not including this date, which must be later than the date the membership starts and later than the creation date of the composite portfolio. An end is accepted only when the constituent has every sub-holding key of the composite portfolio. When not supplied, the constituent is added. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId portfolioId = new ResourceId();

ChangeCompositePortfolioMembershipRequest changeCompositePortfolioMembershipRequestInstance = new ChangeCompositePortfolioMembershipRequest(
    portfolioId: portfolioId,
    fromDate: fromDate,
    toDate: toDate);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

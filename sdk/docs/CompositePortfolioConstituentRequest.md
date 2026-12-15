# Lusid.Sdk.Model.CompositePortfolioConstituentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PortfolioId** | [**ResourceId**](ResourceId.md) |  | 
**FromDate** | **DateTimeOffset?** | The effective date from which the constituent is a member of the composite portfolio. Defaults to the constituent&#39;s creation date. A date later than the constituent&#39;s creation date is accepted only when the constituent has every sub-holding key of the composite portfolio. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId portfolioId = new ResourceId();

CompositePortfolioConstituentRequest compositePortfolioConstituentRequestInstance = new CompositePortfolioConstituentRequest(
    portfolioId: portfolioId,
    fromDate: fromDate);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

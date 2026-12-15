# Lusid.Sdk.Model.PortfolioHoldingEntitlementRequest
A holding entitlement to create or update, with the portfolio it belongs to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PortfolioId** | [**ResourceId**](ResourceId.md) |  | 
**HoldingEntitlement** | [**HoldingEntitlementRequest**](HoldingEntitlementRequest.md) |  | 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId portfolioId = new ResourceId();
HoldingEntitlementRequest holdingEntitlement = new HoldingEntitlementRequest();

PortfolioHoldingEntitlementRequest portfolioHoldingEntitlementRequestInstance = new PortfolioHoldingEntitlementRequest(
    portfolioId: portfolioId,
    holdingEntitlement: holdingEntitlement);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

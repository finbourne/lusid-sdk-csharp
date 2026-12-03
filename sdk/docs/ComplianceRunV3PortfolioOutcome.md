# Lusid.Sdk.Model.ComplianceRunV3PortfolioOutcome
The outcome of a saved compliance run's result for one portfolio.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PortfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**Outcome** | **string** | Available values: Success, Warning, Failure, MissingData, Errored. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId? portfolioId = new ResourceId();

string outcome = "example outcome";

ComplianceRunV3PortfolioOutcome complianceRunV3PortfolioOutcomeInstance = new ComplianceRunV3PortfolioOutcome(
    portfolioId: portfolioId,
    outcome: outcome);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

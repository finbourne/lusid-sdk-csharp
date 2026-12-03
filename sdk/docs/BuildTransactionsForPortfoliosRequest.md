# Lusid.Sdk.Model.BuildTransactionsForPortfoliosRequest
The request used to build transactions across a set of transaction portfolios.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PortfolioIds** | [**List&lt;PortfolioEntityId&gt;**](PortfolioEntityId.md) | The transaction portfolios to build transactions for. Each must be a single transaction portfolio, not a portfolio group. Repeated identifiers are built once. | 
**QueryParameters** | [**TransactionQueryParameters**](TransactionQueryParameters.md) |  | 

```csharp
using Lusid.Sdk.Model;
using System;

List<PortfolioEntityId> portfolioIds = new List<PortfolioEntityId>();
TransactionQueryParameters queryParameters = new TransactionQueryParameters();

BuildTransactionsForPortfoliosRequest buildTransactionsForPortfoliosRequestInstance = new BuildTransactionsForPortfoliosRequest(
    portfolioIds: portfolioIds,
    queryParameters: queryParameters);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

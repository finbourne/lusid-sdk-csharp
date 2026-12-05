# Lusid.Sdk.Model.ApplicableHoldingEntitlement
What a holding entitlement booked in a portfolio, or why it booked nothing.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**HoldingEntitlementId** | **string** |  | 
**PortfolioId** | [**ResourceId**](ResourceId.md) |  | 
**HoldingEntitlementPortfolioId** | [**ResourceId**](ResourceId.md) |  | 
**HoldingId** | **long** |  | 
**InstrumentScope** | **string** |  | 
**LusidInstrumentId** | **string** |  | 
**ExDate** | **DateTimeOffset** |  | 
**Status** | **string** |  | 
**Transactions** | [**List&lt;Transaction&gt;**](Transaction.md) |  | [optional] 
**Diagnostics** | [**List&lt;TransactionDiagnostics&gt;**](TransactionDiagnostics.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string holdingEntitlementId = "holdingEntitlementId";
ResourceId portfolioId = new ResourceId();
ResourceId holdingEntitlementPortfolioId = new ResourceId();
string instrumentScope = "instrumentScope";
string lusidInstrumentId = "lusidInstrumentId";
string status = "status";
List<Transaction> transactions = new List<Transaction>();
List<TransactionDiagnostics> diagnostics = new List<TransactionDiagnostics>();

ApplicableHoldingEntitlement applicableHoldingEntitlementInstance = new ApplicableHoldingEntitlement(
    holdingEntitlementId: holdingEntitlementId,
    portfolioId: portfolioId,
    holdingEntitlementPortfolioId: holdingEntitlementPortfolioId,
    holdingId: holdingId,
    instrumentScope: instrumentScope,
    lusidInstrumentId: lusidInstrumentId,
    exDate: exDate,
    status: status,
    transactions: transactions,
    diagnostics: diagnostics);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.NavTypeHoldingsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NavTypeCode** | **string** | The code of the NAV type whose holdings are set. When not provided the primary NAV type is used. | [optional] 
**Holdings** | [**List&lt;AdjustHoldingRequest&gt;**](AdjustHoldingRequest.md) | The complete set of target holdings for the NAV type&#39;s derived portfolio. | 
**ReconciliationMethods** | **List&lt;string&gt;** | Optional parameter for specifying a reconciliation method: e.g. FxForward. Available values: FxForward. | [optional] 
**OverrideMovementName** | **string** | Optional parameter to override movement name for the set holdings. | [optional] 
**OverrideOffsetMovementName** | **string** | Optional parameter to create an additional offset movement for the set holdings with this new name and transaction type: CarryAsPnl. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string navTypeCode = "example navTypeCode";
List<AdjustHoldingRequest> holdings = new List<AdjustHoldingRequest>();
List<string> reconciliationMethods = new List<string>();
string overrideMovementName = "example overrideMovementName";
string overrideOffsetMovementName = "example overrideOffsetMovementName";

NavTypeHoldingsRequest navTypeHoldingsRequestInstance = new NavTypeHoldingsRequest(
    navTypeCode: navTypeCode,
    holdings: holdings,
    reconciliationMethods: reconciliationMethods,
    overrideMovementName: overrideMovementName,
    overrideOffsetMovementName: overrideOffsetMovementName);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

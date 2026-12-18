# Lusid.Sdk.Model.TaxClient
A client of the tax area: a life company, which is a Fund that holds member Funds in a fund structure and is  inside the UK chargeable gains regime.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | [**ResourceId**](ResourceId.md) |  | 
**DisplayName** | **string** | The name of the client, which is that of the company&#39;s own Fund. | 
**MemberFunds** | [**List&lt;ResourceId&gt;**](ResourceId.md) | The member Funds the company holds that the caller can read, ordered by scope and code. | 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId id = new ResourceId();
string displayName = "displayName";
List<ResourceId> memberFunds = new List<ResourceId>();

TaxClient taxClientInstance = new TaxClient(
    id: id,
    displayName: displayName,
    memberFunds: memberFunds);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

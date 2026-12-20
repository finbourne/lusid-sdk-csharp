# Lusid.Sdk.Model.UnresolvedCustodianAccountType

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountType** | **string** |  | 
**AccountSelector** | **string** | Available values: From, To. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string accountType = "accountType";
string accountSelector = "example accountSelector";

UnresolvedCustodianAccountType unresolvedCustodianAccountTypeInstance = new UnresolvedCustodianAccountType(
    accountType: accountType,
    accountSelector: accountSelector);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

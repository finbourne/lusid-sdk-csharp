# Lusid.Sdk.Model.TransactionConfigurationTypeAlias

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | The transaction type | 
**Description** | **string** | Brief description of the transaction | 
**TransactionClass** | **string** | Relates types of a similar class. E.g. Buy/Sell, StockIn/StockOut | 
**TransactionGroup** | **string** | Group is a set of codes related to a source, or sync. DEPRECATED: This field will be removed, use &#x60;Source&#x60; instead | [optional] 
**Source** | **string** | Used to group a set of transaction types | [optional] 
**TransactionRoles** | **string** | Transactions role within a class. E.g. Increase a long position. Available values: None, LongLonger, LongShorter, ShortShorter, Shorter, ShortLonger, Longer, AllRoles. | 
**IsDefault** | **bool** | IsDefault is a flag that denotes the default alias for a source. There can only be, at most, one per source. | [optional] 
**Name** | **string** | An optional readable name for the transaction type. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string type = "type";
string description = "description";
string transactionClass = "transactionClass";
string transactionGroup = "example transactionGroup";
string source = "example source";
string transactionRoles = "transactionRoles";
bool isDefault = //"True";
string name = "example name";

TransactionConfigurationTypeAlias transactionConfigurationTypeAliasInstance = new TransactionConfigurationTypeAlias(
    type: type,
    description: description,
    transactionClass: transactionClass,
    transactionGroup: transactionGroup,
    source: source,
    transactionRoles: transactionRoles,
    isDefault: isDefault,
    name: name);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

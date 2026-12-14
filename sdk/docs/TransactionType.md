# Lusid.Sdk.Model.TransactionType

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Aliases** | [**List&lt;TransactionTypeAlias&gt;**](TransactionTypeAlias.md) | List of transaction types that map to this specific transaction configuration | 
**Movements** | [**List&lt;TransactionTypeMovement&gt;**](TransactionTypeMovement.md) | Movement data for the transaction type | 
**Properties** | [**Dictionary&lt;string, PerpetualProperty&gt;**](PerpetualProperty.md) | Properties attached to the transaction type | [optional] 
**Calculations** | [**List&lt;TransactionTypeCalculation&gt;**](TransactionTypeCalculation.md) | Calculations to be performed for the transaction type | [optional] 
**Scope** | **string** | The scope in which the transaction type exists. | [optional] 
**Metadata** | **Dictionary&lt;string, List&lt;ResponseMetaData&gt;&gt;** | Contains warnings related to the transaction type as saved, such as a copy of a platform transaction type whose movement lacks an option the platform&#39;s type now carries. | [optional] 
**Links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

List<TransactionTypeAlias> aliases = new List<TransactionTypeAlias>();
List<TransactionTypeMovement> movements = new List<TransactionTypeMovement>();
Dictionary<string, PerpetualProperty> properties = new Dictionary<string, PerpetualProperty>();
List<TransactionTypeCalculation> calculations = new List<TransactionTypeCalculation>();
string scope = "example scope";
Dictionary<string, List<ResponseMetaData>> metadata = new Dictionary<string, List<ResponseMetaData>>();
List<Link> links = new List<Link>();

TransactionType transactionTypeInstance = new TransactionType(
    aliases: aliases,
    movements: movements,
    properties: properties,
    calculations: calculations,
    scope: scope,
    metadata: metadata,
    links: links);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

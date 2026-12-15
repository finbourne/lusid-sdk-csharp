# Lusid.Sdk.Model.SplitMapping

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TransactionClasses** | **List&lt;string&gt;** |  | 
**BucketSet** | **string** |  | 
**Components** | **Dictionary&lt;string, string&gt;** |  | 
**TotalRateRounding** | [**SplitRateRounding**](SplitRateRounding.md) |  | [optional] 
**PostDilutionToFund** | **bool?** |  | [optional] 
**Variants** | **Dictionary&lt;string, string&gt;** |  | [optional] 
**PostRoundingToFund** | **bool?** |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

List<string> transactionClasses = new List<string>();
string bucketSet = "bucketSet";
Dictionary<string, string> components = new Dictionary<string, string>();
SplitRateRounding? totalRateRounding = new SplitRateRounding();

bool? postDilutionToFund = //"True";
Dictionary<string, string> variants = new Dictionary<string, string>();
bool? postRoundingToFund = //"True";

SplitMapping splitMappingInstance = new SplitMapping(
    transactionClasses: transactionClasses,
    bucketSet: bucketSet,
    components: components,
    totalRateRounding: totalRateRounding,
    postDilutionToFund: postDilutionToFund,
    variants: variants,
    postRoundingToFund: postRoundingToFund);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

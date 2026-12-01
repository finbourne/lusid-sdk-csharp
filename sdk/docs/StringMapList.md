# Lusid.Sdk.Model.StringMapList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ReferenceListType** | **string** | The reference list values. Available values: PortfolioGroupIdList, PortfolioIdList, AddressKeyList, StringList, InstrumentList, DecimalList, PropertyList, FundIdList, FilteredFundIdList, FilteredPortfolioIdList, StringMapList. | 
**Values** | [**List&lt;StringMapPair&gt;**](StringMapPair.md) | The source-to-target string mappings in the list, returned in the order they were upserted. Each sourceValue must be unique (case-sensitive). | 

```csharp
using Lusid.Sdk.Model;
using System;

List<StringMapPair> values = new List<StringMapPair>();

StringMapList stringMapListInstance = new StringMapList(
    values: values);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

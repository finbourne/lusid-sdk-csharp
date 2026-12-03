# Lusid.Sdk.Model.FundIdList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ReferenceListType** | **string** | The reference list values. Available values: PortfolioGroupIdList, PortfolioIdList, AddressKeyList, StringList, InstrumentList, DecimalList, PropertyList, FundIdList, FilteredFundIdList, FilteredPortfolioIdList, StringMapList. | 
**Values** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | 
**NavTypeCodesHint** | **List&lt;string&gt;** | The NAV type codes this list nominates, in priority order; entries may contain &#39;*&#39; wildcards.  For each entry that names no NAV type of its own, the first matching code the fund defines is  picked. An empty hint picks the fund&#39;s primary (official) NAV type; when nothing matches,  NavTypeFallback decides. Optional. | [optional] 
**EntryNavTypeCodes** | **List&lt;string&gt;** | The NAV type code each entry of Values runs on, by position, so the same fund can appear more than  once with different NAV types. An empty string leaves that entry to NavTypeCodesHint. Each other  code must be one the fund defines. Optional; when given it must have one element per entry of Values. | [optional] 
**NavTypeFallback** | **string** | Available values: Primary, Exclude. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

List<ResourceId> values = new List<ResourceId>();
List<string> navTypeCodesHint = new List<string>();
List<string> entryNavTypeCodes = new List<string>();
string navTypeFallback = "example navTypeFallback";

FundIdList fundIdListInstance = new FundIdList(
    values: values,
    navTypeCodesHint: navTypeCodesHint,
    entryNavTypeCodes: entryNavTypeCodes,
    navTypeFallback: navTypeFallback);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.GetCustodianAccountsByPortfolioIdsResponse
The response from getting Custodian Accounts by portfolio id.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Values** | **Dictionary&lt;string, List&lt;CustodianAccount&gt;&gt;** | The Custodian Accounts of each requested portfolio that has at least one, keyed by the portfolio&#39;s {scope}/{code}. | [optional] 
**Failed** | [**Dictionary&lt;string, ErrorDetail&gt;**](ErrorDetail.md) | The requested portfolios for which no Custodian Accounts are returned, keyed by the portfolio&#39;s {scope}/{code}, along with the nature of the failure. | [optional] 
**Links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

Dictionary<string, List<CustodianAccount>> values = new Dictionary<string, List<CustodianAccount>>();
Dictionary<string, ErrorDetail> failed = new Dictionary<string, ErrorDetail>();
List<Link> links = new List<Link>();

GetCustodianAccountsByPortfolioIdsResponse getCustodianAccountsByPortfolioIdsResponseInstance = new GetCustodianAccountsByPortfolioIdsResponse(
    values: values,
    failed: failed,
    links: links);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

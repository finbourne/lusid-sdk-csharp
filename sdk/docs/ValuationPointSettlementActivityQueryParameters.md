# Lusid.Sdk.Model.ValuationPointSettlementActivityQueryParameters

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Start** | [**DateOrDiaryEntry**](DateOrDiaryEntry.md) |  | [optional] 
**End** | [**DateOrDiaryEntry**](DateOrDiaryEntry.md) |  | 
**Variant** | **string** | The variant of the end valuation point, which can only be given when it is an Estimate. | [optional] 
**Filter** | **string** | Expression to filter the results. Every field returned can be filtered on, as can every property asked for, for example \&quot;settlementActivity.activityBasis eq &#39;Instruction&#39;\&quot;. | [optional] 
**TransactionPropertyKeys** | **List&lt;string&gt;** | Property keys from the &#39;Transaction&#39; domain to decorate onto each row&#39;s transaction. | [optional] 
**SettlementInstructionPropertyKeys** | **List&lt;string&gt;** | Property keys from the &#39;SettlementInstruction&#39; domain to decorate onto each row&#39;s settlement instruction. | [optional] 
**CustodianAccountPropertyKeys** | **List&lt;string&gt;** | Property keys from the &#39;CustodianAccount&#39; domain to decorate onto each row&#39;s custodian account. | [optional] 
**InstrumentPropertyKeys** | **List&lt;string&gt;** | Property keys from the &#39;Instrument&#39; domain to decorate onto each row, for the instrument it settles. | [optional] 
**PortfolioPropertyKeys** | **List&lt;string&gt;** | Property keys from the &#39;Portfolio&#39; domain to decorate onto each row, for its portfolio. | [optional] 
**Limit** | **int?** | When paginating, limit the number of returned results to this many. Defaults to 100 if not specified. | [optional] 
**Page** | **string** | The pagination token to use to continue listing settlement activity from a previous call. The other fields must be as they were in that call. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

DateOrDiaryEntry? start = new DateOrDiaryEntry();

DateOrDiaryEntry end = new DateOrDiaryEntry();
string variant = "example variant";
string filter = "example filter";
List<string> transactionPropertyKeys = new List<string>();
List<string> settlementInstructionPropertyKeys = new List<string>();
List<string> custodianAccountPropertyKeys = new List<string>();
List<string> instrumentPropertyKeys = new List<string>();
List<string> portfolioPropertyKeys = new List<string>();
string page = "example page";

ValuationPointSettlementActivityQueryParameters valuationPointSettlementActivityQueryParametersInstance = new ValuationPointSettlementActivityQueryParameters(
    start: start,
    end: end,
    variant: variant,
    filter: filter,
    transactionPropertyKeys: transactionPropertyKeys,
    settlementInstructionPropertyKeys: settlementInstructionPropertyKeys,
    custodianAccountPropertyKeys: custodianAccountPropertyKeys,
    instrumentPropertyKeys: instrumentPropertyKeys,
    portfolioPropertyKeys: portfolioPropertyKeys,
    limit: limit,
    page: page);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

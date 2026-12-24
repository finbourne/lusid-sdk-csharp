# Lusid.Sdk.Model.LiquidityScheduleRow
How fast the holdings a row matches can be sold or redeemed under a scenario. Rows are read in order and only  the first row that matches a holding applies to it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | **string** | The code of the row, unique within the schedule. Reported as the rule on each holding the row matches. | 
**InstrumentFilter** | **string** | A filter in the language of a price shift&#39;s filter, read against each valuation row; scope and identifiers[...] are not supported. The row may also be read directly with AddressKeys[...], for example AddressKeys[CustodianAccount/CustodianAccountId/Code]. When omitted the row matches every holding. | [optional] 
**Frequency** | **string** | How often the holding can be sold or redeemed, as a positive tenor such as &#39;1M&#39; or &#39;1BD&#39;, where BD counts weekdays. | [optional] 
**Notice** | **string** | The notice needed before a window, as a positive tenor. Omit for no notice. | [optional] 
**Settlement** | **string** | The time from a window to cash, as a positive tenor. Omit for cash on the window date. | [optional] 
**FractionPerWindow** | **decimal?** | The share of the holding&#39;s value that can leave in one window, above 0 and up to 1. | [optional] 
**SuspendedFor** | **string** | No window opens before the effective date plus this positive tenor. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string code = "code";
string instrumentFilter = "example instrumentFilter";
string frequency = "example frequency";
string notice = "example notice";
string settlement = "example settlement";
string suspendedFor = "example suspendedFor";

LiquidityScheduleRow liquidityScheduleRowInstance = new LiquidityScheduleRow(
    code: code,
    instrumentFilter: instrumentFilter,
    frequency: frequency,
    notice: notice,
    settlement: settlement,
    fractionPerWindow: fractionPerWindow,
    suspendedFor: suspendedFor);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.TaxChange

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | An identifier unique within a read, built from the level and the item id. | 
**Level** | **string** | The level of the tax records the item sits at. Available values: ReturnLine, Provision, PoolRecord, Holding, DisposalMatch, Classification, Acknowledgement. A Provision is that of one valuation point of the Tax NAV type and a Classification that of one instrument. An Acknowledgement is not a tax record: it is an acknowledgement of the late changes to a Final return, always Added, with the digest acknowledged and the reason as its fields and who acknowledged and when on its cause. | 
**ItemId** | **string** | The identity of the item within its level, the same at both as-at times. Pass it as itemId, with the level, to compare the one item. A ReturnLine is LineA, LineD or LineLR; a Provision is navTypeCode:valuationPointCode; a Holding is portfolioScope/portfolioCode:instrument; a PoolRecord is a Holding&#39;s id followed by :role; a DisposalMatch is portfolioScope/portfolioCode:transactionId:instrument:matchRule; a Classification is the instrument; an Acknowledgement is its place among the period&#39;s acknowledgements, as six digits. | 
**ChangeType** | **string** | How the item differs between the two as-at times. Available values: Added (known only at toAsAt), Removed (known only at fromAsAt), Changed. | 
**TaxPeriod** | [**TaxAccountingPeriod**](TaxAccountingPeriod.md) |  | 
**PeriodClosed** | **bool** | Whether the period&#39;s tax return was Final at toAsAt. | 
**Portfolio** | [**ResourceId**](ResourceId.md) |  | [optional] 
**InstrumentId** | **string** | The LUSID unique identifier of the item&#39;s instrument. Absent for an item with no instrument. | [optional] 
**InstrumentName** | **string** | The name of the item&#39;s instrument at toAsAt. Absent for an item with no instrument. | [optional] 
**Description** | **string** | A description of the item. | 
**Fields** | [**List&lt;TaxChangeField&gt;**](TaxChangeField.md) | Every figure of the item at the two as-at times, whether or not it changed. | 
**Causes** | [**List&lt;TaxChangeCause&gt;**](TaxChangeCause.md) | The changes written after fromAsAt and no later than toAsAt that explain the row. Empty where no cause can be attributed. More than one where several changes explain it. | 

```csharp
using Lusid.Sdk.Model;
using System;

string id = "id";
string level = "level";
string itemId = "itemId";
string changeType = "changeType";
TaxAccountingPeriod taxPeriod = new TaxAccountingPeriod();
bool periodClosed = //"True";
ResourceId? portfolio = new ResourceId();

string instrumentId = "example instrumentId";
string instrumentName = "example instrumentName";
string description = "description";
List<TaxChangeField> fields = new List<TaxChangeField>();
List<TaxChangeCause> causes = new List<TaxChangeCause>();

TaxChange taxChangeInstance = new TaxChange(
    id: id,
    level: level,
    itemId: itemId,
    changeType: changeType,
    taxPeriod: taxPeriod,
    periodClosed: periodClosed,
    portfolio: portfolio,
    instrumentId: instrumentId,
    instrumentName: instrumentName,
    description: description,
    fields: fields,
    causes: causes);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

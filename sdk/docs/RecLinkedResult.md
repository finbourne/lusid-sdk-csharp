# Lusid.Sdk.Model.RecLinkedResult
A rec result of a different rec type whose items share an identifier with this result's items, the keys that  established the link, and the instance whose run established it. Links are symmetric: the linked result carries  one back with the same linkedInInstance.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The id of the linked result, as carried in that result&#39;s own id field, e.g. &#39;CashHolding-break-3&#39;. Unique within the linked result&#39;s own instance. | 
**RecType** | **string** | The rec type of the linked result. Always differs from this result&#39;s rec type. Available values: Holding, CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, External, Instrument, LegalEntity, Portfolio, CustomEntity, Person. | 
**LinkedBy** | [**RecLinkedBy**](RecLinkedBy.md) |  | 
**Instance** | [**RecLinkedResultInstance**](RecLinkedResultInstance.md) |  | 
**LinkedInInstance** | [**RecInstanceId**](RecInstanceId.md) |  | 

```csharp
using Lusid.Sdk.Model;
using System;

string id = "id";
string recType = "recType";
RecLinkedBy linkedBy = new RecLinkedBy();
RecLinkedResultInstance instance = new RecLinkedResultInstance();
RecInstanceId linkedInInstance = new RecInstanceId();

RecLinkedResult recLinkedResultInstance = new RecLinkedResult(
    id: id,
    recType: recType,
    linkedBy: linkedBy,
    instance: instance,
    linkedInInstance: linkedInInstance);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.TaxChangeField

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | The name of the figure, for example Units, Cost, IndexedCost, ChargeableGain, Amount, ProvisionAmount, Status or Leaf. | 
**Before** | **decimal?** | The figure at fromAsAt, where it is a number. Absent when the item was not known at fromAsAt. | [optional] 
**After** | **decimal?** | The figure at toAsAt, where it is a number. Absent when the item was not known at toAsAt. | [optional] 
**BeforeText** | **string** | The figure at fromAsAt, where it is not a number. Absent when the item was not known at fromAsAt. | [optional] 
**AfterText** | **string** | The figure at toAsAt, where it is not a number. Absent when the item was not known at toAsAt. | [optional] 
**Changed** | **bool** | Whether the figure differs between the two as-at times. | 

```csharp
using Lusid.Sdk.Model;
using System;

string name = "name";
string beforeText = "example beforeText";
string afterText = "example afterText";
bool changed = //"True";

TaxChangeField taxChangeFieldInstance = new TaxChangeField(
    name: name,
    before: before,
    after: after,
    beforeText: beforeText,
    afterText: afterText,
    changed: changed);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.TaxLateChangeFigure

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | The name of the figure. Available values: LineA, LineD, LineLR, LedgerCapitalGainLoss. | 
**Description** | **string** | A description of the figure. | 
**Before** | **decimal** | The figure as the return was finalised. | 
**After** | **decimal** | The figure as it stands at asAt. | 
**Change** | **decimal** | The figure as it stands less the figure as finalised. | 

```csharp
using Lusid.Sdk.Model;
using System;

string name = "name";
string description = "description";decimal before = "before";
decimal after = "after";
decimal change = "change";


TaxLateChangeFigure taxLateChangeFigureInstance = new TaxLateChangeFigure(
    name: name,
    description: description,
    before: before,
    after: after,
    change: change);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

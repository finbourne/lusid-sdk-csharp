# Lusid.Sdk.Model.NextPeriodApportionment
The latest apportionment factors recalculated against a final valuation point, for the period after it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarVersion** | **int** | The version of the factors. Each recalculation against the valuation point adds a version; earlier ones are kept. | 
**CalculatedAsAt** | **DateTimeOffset** | The asAt the factors were recalculated at. | 
**Nodes** | [**List&lt;NextPeriodApportionmentNode&gt;**](NextPeriodApportionmentNode.md) | The factors for the fund, and for each allocation group the fund apportions within. | 

```csharp
using Lusid.Sdk.Model;
using System;

List<NextPeriodApportionmentNode> nodes = new List<NextPeriodApportionmentNode>();

NextPeriodApportionment nextPeriodApportionmentInstance = new NextPeriodApportionment(
    varVersion: varVersion,
    calculatedAsAt: calculatedAsAt,
    nodes: nodes);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.TaxReturnPriorPeriodLine

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PeriodId** | **string** | The label of the earlier period the line is for. | [optional] 
**LineA** | **decimal** | Line A of the earlier period as its records now give it, less line A as filed, less any part an earlier return already carried. | [optional] 
**LineD** | **decimal** | The deemed-disposal instalments of the earlier period as its records now give them, less those filed, less any part an earlier return already carried. | [optional] 
**LineLR** | **decimal** | Line LR of the earlier period as its records now give it, less line LR as filed, less any part an earlier return already carried. | [optional] 
**Total** | **decimal** | The sum of the line A, line D and line LR differences for the earlier period. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string periodId = "example periodId";decimal? lineA = "example lineA";decimal? lineD = "example lineD";decimal? lineLR = "example lineLR";decimal? total = "example total";

TaxReturnPriorPeriodLine taxReturnPriorPeriodLineInstance = new TaxReturnPriorPeriodLine(
    periodId: periodId,
    lineA: lineA,
    lineD: lineD,
    lineLR: lineLR,
    total: total);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

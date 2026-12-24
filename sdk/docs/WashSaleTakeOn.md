# Lusid.Sdk.Model.WashSaleTakeOn
What a tax-lot taken on by a portfolio elected into the UsWashSales loss deferral regime already carries under  the US wash sale rule: the disallowed losses sitting in its shares and the date their holding period runs from

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Adjustment** | **decimal** |  | 
**HoldingStartDate** | **DateTimeOffset?** |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;
decimal adjustment = "adjustment";


WashSaleTakeOn washSaleTakeOnInstance = new WashSaleTakeOn(
    adjustment: adjustment,
    holdingStartDate: holdingStartDate);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

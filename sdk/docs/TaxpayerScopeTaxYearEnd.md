# Lusid.Sdk.Model.TaxpayerScopeTaxYearEnd
The last day of a taxpayer's tax year, as a month and a day of that month.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Month** | **int** | The month of the last day of the tax year, from 1 to 12. | 
**Day** | **int** | The day of the month of the last day of the tax year. It must be a day the month has in every year, so 29 February is not accepted. 28 February means the last day of February, so a tax year that ends in February ends on 29 February in a leap year. A 52-53 week tax year cannot be stored. | 

```csharp
using Lusid.Sdk.Model;
using System;


TaxpayerScopeTaxYearEnd taxpayerScopeTaxYearEndInstance = new TaxpayerScopeTaxYearEnd(
    month: month,
    day: day);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

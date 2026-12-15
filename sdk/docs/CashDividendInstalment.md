# Lusid.Sdk.Model.CashDividendInstalment
One instalment of a CashElection on a CashDividendEvent: a part of the election's dividend rate that pays on  its own date. An instalment whose payment date is not yet announced stays on the event and counts toward the  election's rate, but books nothing until the date is added.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstalmentKey** | **string** | Identity of the instalment within its election, unique per election. Carried into the generated transaction id, so amending one instalment leaves the others&#39; transactions unchanged. | 
**DividendRate** | **decimal** | Per-unit amount of this instalment, in the parent election&#39;s dividend currency. | 
**PaymentDate** | **DateTimeOffset?** | The date this instalment pays, on or after the event&#39;s exDate. Omit it while the date is not yet announced: the instalment then books nothing until the event is upserted again with the date. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string instalmentKey = "instalmentKey";decimal dividendRate = "dividendRate";


CashDividendInstalment cashDividendInstalmentInstance = new CashDividendInstalment(
    instalmentKey: instalmentKey,
    dividendRate: dividendRate,
    paymentDate: paymentDate);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

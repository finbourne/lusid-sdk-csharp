# Lusid.Sdk.Model.AmortisationRecognition
The amortisation a holding recognised on a recognition date of its NAV type's schedule, one row per tax lot.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RecognitionDate** | **DateTimeOffset** |  | [optional] 
**Lots** | [**List&lt;RecognisedLotAmortisation&gt;**](RecognisedLotAmortisation.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

List<RecognisedLotAmortisation> lots = new List<RecognisedLotAmortisation>();

AmortisationRecognition amortisationRecognitionInstance = new AmortisationRecognition(
    recognitionDate: recognitionDate,
    lots: lots);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

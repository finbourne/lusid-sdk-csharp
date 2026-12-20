# Lusid.Sdk.Model.RealisedGainLossRecognition
For a sale on a NAV type that recognises amortisation on a schedule: the amortisation the sold units had recognised  at the last recognition date before the sale, and the catch-up the sale realises on top of it. Together they are  the sale's realised amortisation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RecognitionDate** | **DateTimeOffset** |  | [optional] 
**PreviouslyRecognised** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] 
**PreviouslyRecognisedPortfolioCcy** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] 
**CatchUp** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] 
**CatchUpPortfolioCcy** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

AmortisationComponents? previouslyRecognised = new AmortisationComponents();

AmortisationComponents? previouslyRecognisedPortfolioCcy = new AmortisationComponents();

AmortisationComponents? catchUp = new AmortisationComponents();

AmortisationComponents? catchUpPortfolioCcy = new AmortisationComponents();


RealisedGainLossRecognition realisedGainLossRecognitionInstance = new RealisedGainLossRecognition(
    recognitionDate: recognitionDate,
    previouslyRecognised: previouslyRecognised,
    previouslyRecognisedPortfolioCcy: previouslyRecognisedPortfolioCcy,
    catchUp: catchUp,
    catchUpPortfolioCcy: catchUpPortfolioCcy);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

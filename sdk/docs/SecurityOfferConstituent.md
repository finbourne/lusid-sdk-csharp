# Lusid.Sdk.Model.SecurityOfferConstituent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NewInstrument** | [**NewInstrument**](NewInstrument.md) |  | 
**UnitsRatio** | [**UnitsRatio**](UnitsRatio.md) |  | 
**SettlementDate** | **DateTimeOffset** |  | 
**MinPieceSize** | **decimal?** |  | [optional] 
**MinIncrement** | **decimal?** |  | [optional] 
**CostAllocationFactor** | **decimal?** | Optional. The share of the cost of the old holding that is carried to this constituent, from 0 to 1. Only supported on a BankruptcyEvent. Supply it on every security constituent of the election or on none. Without a cash constituent the factors must add up to 1 (within 0.000001). With a cash constituent the cash share of the cost is 1 minus the sum of the factors. Without it the cost is split by the units each constituent delivers. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

NewInstrument newInstrument = new NewInstrument();
UnitsRatio unitsRatio = new UnitsRatio();

SecurityOfferConstituent securityOfferConstituentInstance = new SecurityOfferConstituent(
    newInstrument: newInstrument,
    unitsRatio: unitsRatio,
    settlementDate: settlementDate,
    minPieceSize: minPieceSize,
    minIncrement: minIncrement,
    costAllocationFactor: costAllocationFactor);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.ValuationPointInstrumentEvent
An instrument event used by a Valuation Point, including its origin

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InstrumentEvent** | [**InstrumentEventHolder**](InstrumentEventHolder.md) |  | [optional] 
**ValuationPointOrigin** | **string** | Whether the event was in the Valuation Point when it was struck (Original), was added by a NAV activity adjustment (Added), or both (OriginalAndAdded). Available values: None, Original, Added, OriginalAndAdded. | [optional] 
**AddedOriginValuationPointCode** | **string** | The code of the Valuation Point whose NAV activity adjustment added the event. Only given for an added event. | [optional] 
**AddedOriginValuationPointVariantCode** | **string** | The variant of the Valuation Point whose NAV activity adjustment added the event. Only given for an added event, and not when that Valuation Point is Final. | [optional] 
**ValuationPointOriginSource** | **string** | The source of the NAV activity adjustment that added the event, which is the source to send when deleting that adjustment. Only given for an added event. Available values: Undefined, Manual, Auto. | [optional] 
**AsAt** | **DateTimeOffset** | For an added event, the asAt of the NAV activity adjustment that added it, which is the asAt to send when upserting or deleting that adjustment. For an original event, the asAt of the version of the event that the Valuation Point uses. | [optional] 
**SupportsNavActivityAdjustment** | **bool** | Whether a Valuation Point applies a NAV activity adjustment that names the event. It is false for an event the Fund&#39;s portfolios only inherit from a parent corporate action source: such an adjustment is accepted and the Valuation Point does not use it. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

InstrumentEventHolder? instrumentEvent = new InstrumentEventHolder();

string valuationPointOrigin = "example valuationPointOrigin";
string addedOriginValuationPointCode = "example addedOriginValuationPointCode";
string addedOriginValuationPointVariantCode = "example addedOriginValuationPointVariantCode";
string valuationPointOriginSource = "example valuationPointOriginSource";
bool supportsNavActivityAdjustment = //"True";

ValuationPointInstrumentEvent valuationPointInstrumentEventInstance = new ValuationPointInstrumentEvent(
    instrumentEvent: instrumentEvent,
    valuationPointOrigin: valuationPointOrigin,
    addedOriginValuationPointCode: addedOriginValuationPointCode,
    addedOriginValuationPointVariantCode: addedOriginValuationPointVariantCode,
    valuationPointOriginSource: valuationPointOriginSource,
    asAt: asAt,
    supportsNavActivityAdjustment: supportsNavActivityAdjustment);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

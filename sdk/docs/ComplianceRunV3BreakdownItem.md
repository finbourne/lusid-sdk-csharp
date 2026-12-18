# Lusid.Sdk.Model.ComplianceRunV3BreakdownItem
An item that went into a group of a V3 compliance rule breakdown.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Available values: Holding, Order. | [optional] 
**InstrumentId** | **string** |  | [optional] 
**HoldingId** | **string** |  | [optional] 
**OrderId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**HoldingType** | **string** |  | [optional] 
**InstrumentType** | **string** |  | [optional] 
**Properties** | **Dictionary&lt;string, Object&gt;** |  | [optional] 
**PvInReportCcy** | **decimal?** |  | [optional] 
**ExposureInReportCcy** | **decimal?** |  | [optional] 
**Units** | **decimal?** |  | [optional] 
**Counted** | **bool** |  | [optional] 
**NotCountedBy** | **string** | Available values: MeasureFilter, MissingData, OtherLeg. | [optional] 
**Contribution** | **decimal?** |  | [optional] 
**ShareOfGroup** | **decimal?** |  | [optional] 
**ShareOfDenominator** | **decimal?** |  | [optional] 
**DenominatorContribution** | **decimal?** |  | [optional] 
**Decisive** | **bool?** |  | [optional] 
**Reason** | **string** |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string type = "example type";
string instrumentId = "example instrumentId";
string holdingId = "example holdingId";
ResourceId? orderId = new ResourceId();

string holdingType = "example holdingType";
string instrumentType = "example instrumentType";
Dictionary<string, Object> properties = new Dictionary<string, Object>();
bool counted = //"True";
string notCountedBy = "example notCountedBy";
bool? decisive = //"True";
string reason = "example reason";

ComplianceRunV3BreakdownItem complianceRunV3BreakdownItemInstance = new ComplianceRunV3BreakdownItem(
    type: type,
    instrumentId: instrumentId,
    holdingId: holdingId,
    orderId: orderId,
    holdingType: holdingType,
    instrumentType: instrumentType,
    properties: properties,
    pvInReportCcy: pvInReportCcy,
    exposureInReportCcy: exposureInReportCcy,
    units: units,
    counted: counted,
    notCountedBy: notCountedBy,
    contribution: contribution,
    shareOfGroup: shareOfGroup,
    shareOfDenominator: shareOfDenominator,
    denominatorContribution: denominatorContribution,
    decisive: decisive,
    reason: reason);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.ComplianceRunV3BreakdownExcludedItem
An item a V3 compliance rule saw but left out before grouping.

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
**ExcludedBy** | **string** | Available values: Filter, AdvancedFilter, NoGroupValue, MissingData. | [optional] 
**Reason** | **string** |  | [optional] 
**DenominatorContribution** | **decimal?** |  | [optional] 
**AdvancedFilterGroup** | [**ComplianceRunV3BreakdownAdvancedFilterGroup**](ComplianceRunV3BreakdownAdvancedFilterGroup.md) |  | [optional] 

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
string excludedBy = "example excludedBy";
string reason = "example reason";
ComplianceRunV3BreakdownAdvancedFilterGroup? advancedFilterGroup = new ComplianceRunV3BreakdownAdvancedFilterGroup();


ComplianceRunV3BreakdownExcludedItem complianceRunV3BreakdownExcludedItemInstance = new ComplianceRunV3BreakdownExcludedItem(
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
    excludedBy: excludedBy,
    reason: reason,
    denominatorContribution: denominatorContribution,
    advancedFilterGroup: advancedFilterGroup);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.DilutionOfNavMeasurement
How the dilution of NAV a net cashflow causes was measured for a DilutionOfNav swing trigger or tier basis.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Side** | **string** | The side the net cashflow trades at: Offer for a net inflow, Bid for a net outflow. | 
**StruckNav** | **decimal?** | The fund&#39;s NAV as struck, the sum of its share classes&#39; NAVs in the fund currency. The spread is measured from it. | [optional] 
**SideNavIncNdc** | **decimal?** | The fund&#39;s NAV at that side including notional dealing costs, in the fund currency, built from the market values and dealing costs the strike summed over its holdings. Absent when it could not be priced or the NAV type&#39;s valuation recipe does not publish it. | [optional] 
**SpreadToSidePct** | **decimal?** | The spread from the struck NAV to the side as a percentage of the side: |side - struck| / side x 100. Absent when the side could not be priced. | [optional] 
**PreviousNav** | **decimal?** | The previous valuation point&#39;s NAV the dilution is a percentage of. Absent when there is none. | [optional] 
**Measure** | **decimal?** | The dilution of NAV: the net cashflow&#39;s magnitude times the spread to the side, as a percentage of the previous NAV. Absent when it could not be measured. | [optional] 
**Withheld** | **bool** | Whether the swing decision was withheld because the side could not be priced. A withheld decision blocks finalisation until a pricingMethodologyOverride is submitted. | 
**Note** | **string** | Why the dilution could not be measured. Absent when it was. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string side = "side";
bool withheld = //"True";
string note = "example note";

DilutionOfNavMeasurement dilutionOfNavMeasurementInstance = new DilutionOfNavMeasurement(
    side: side,
    struckNav: struckNav,
    sideNavIncNdc: sideNavIncNdc,
    spreadToSidePct: spreadToSidePct,
    previousNav: previousNav,
    measure: measure,
    withheld: withheld,
    note: note);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.ReturnsEntity
Returns entity, used for configuring the calculation of aggregated returns.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | [**ResourceId**](ResourceId.md) |  | 
**RecipeId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**RecipeEntity** | **string** | Entity a recipe is retrieved from for use in the aggregated returns calculation. Either RecipeId or RecipeEntity must be specified. Available values: Portfolio, PortfolioGroup, ABOR. | [optional] 
**FeeHandling** | **string** | Configures how fees are handled in the aggregated returns calculation. Available values: Net, Gross. | [optional] 
**FlowHandling** | **string** | How a day&#39;s flows count in the base its calculated return is measured against. EndOfDay, which is the default when unset: the base is the net opening market value, so a flow booked during the day is not in it. BeginningOfDay: the base is the net opening market value plus the day&#39;s net flow. Available values: BeginningOfDay, EndOfDay. | [optional] 
**BusinessCalendar** | **string** | The calendar that picks the business days Volatility is measured over, named by its code among the standard holiday calendars or as scope/code. The return of a day that is not a business day is linked into the next business day. When unset, the business days are Monday to Friday. It is also the calendar FX rates and prices are read with, which matters where a recipe rule looks back in business days. For those reads it must be in the recipe&#39;s calendar scope, which is the standard holiday calendars when the recipe names none. There is a row for every calendar day whatever the calendar. A portfolio group uses the calendar of its own Returns entity, the one the request names. | [optional] 
**HandleFlowDiscrepancy** | **string** | Configures handling for the case where net flows do not match the sum of tagged flows. Available values: TreatAsFlow, TreatAsGainloss, Error. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId id = new ResourceId();
ResourceId? recipeId = new ResourceId();

string recipeEntity = "example recipeEntity";
string feeHandling = "example feeHandling";
string flowHandling = "example flowHandling";
string businessCalendar = "example businessCalendar";
string handleFlowDiscrepancy = "example handleFlowDiscrepancy";

ReturnsEntity returnsEntityInstance = new ReturnsEntity(
    id: id,
    recipeId: recipeId,
    recipeEntity: recipeEntity,
    feeHandling: feeHandling,
    flowHandling: flowHandling,
    businessCalendar: businessCalendar,
    handleFlowDiscrepancy: handleFlowDiscrepancy);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

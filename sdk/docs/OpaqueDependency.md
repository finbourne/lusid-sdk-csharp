# Lusid.Sdk.Model.OpaqueDependency
Represents a dependency that could not be understood as an externally exposed dependency.  If this is an unexpected dependency, then please contact support.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DependencyType** | **string** | Available values: OpaqueDependency, CashDependency, DiscountingDependency, EquityCurveDependency, EquityVolDependency, FxDependency, FxForwardsDependency, FxVolDependency, IndexProjectionDependency, IrVolDependency, QuoteDependency, Vendor, CalendarDependency, InflationFixingDependency, SpreadCurveDependency. | 

```csharp
using Lusid.Sdk.Model;
using System;


OpaqueDependency opaqueDependencyInstance = new OpaqueDependency(
    );
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

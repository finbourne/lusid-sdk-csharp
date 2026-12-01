# Lusid.Sdk.Model.AggregateNumericTolerance

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ReferenceSide** | **string** | Reference side (source of truth). Available values: Left, Right. | 
**AbsoluteThreshold** | **decimal?** | Numeric tolerance absolute value (allowable diff compared to the reference side value). | [optional] 
**RelativeThreshold** | **decimal?** | Allowed difference as a fraction of the reference side value, e.g. 0.01 allows a 1% difference. The fraction is applied to the magnitude of the reference value, so a negative reference is tolerated in the same way as a positive one. | [optional] 
**ThresholdPriority** | **string** | Whether to apply the GreaterOf or LesserOf the absoluteThreshold vs relativeThreshold. Required when both thresholds are provided; must be omitted when only one is. Available values: GreaterOf, LesserOf. | [optional] 
**Offset** | **string** | How the threshold should be applied to the reference side value. Defaults to Either. Available values: Above, Below, Either. | [optional] 
**ToleranceType** | **string** | Polymorphic discriminator. Supported types: CoreStringCross, CoreAttributeOptionality, CoreDateTolerance, Numeric, CoreMatchingSet. Available values: CoreStringCross, CoreAttributeOptionality, CoreDateTolerance, Numeric, CoreMatchingSet. | 
**RuleName** | **string** | The reference name of the rule that this tolerance relaxes. | 
**Condition** | **string** | A condition over the core rule values of a pair, e.g. CoreRules[Currency].leftValue eq &#39;JPY&#39;. CoreRules[&lt;rule&gt;] without a side holds if it holds on either side. For each pair, the first numeric tolerance of the rule whose condition holds is the only one that applies. If its threshold rejects the difference, a later tolerance cannot accept it. If no condition holds, the values must agree exactly. Omit the condition to apply the tolerance to every pair. A rule can have at most one tolerance without a condition, and no two tolerances with the same condition. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string referenceSide = "referenceSide";
string thresholdPriority = "example thresholdPriority";
string offset = "example offset";
string toleranceType = "toleranceType";
string ruleName = "ruleName";
string condition = "example condition";

AggregateNumericTolerance aggregateNumericToleranceInstance = new AggregateNumericTolerance(
    referenceSide: referenceSide,
    absoluteThreshold: absoluteThreshold,
    relativeThreshold: relativeThreshold,
    thresholdPriority: thresholdPriority,
    offset: offset,
    toleranceType: toleranceType,
    ruleName: ruleName,
    condition: condition);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

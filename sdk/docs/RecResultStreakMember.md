# Lusid.Sdk.Model.RecResultStreakMember
A member of a result's streak, tagged relative to the requested result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Result** | [**RecResult**](RecResult.md) |  | 
**StreakTypes** | **List&lt;string&gt;** | Which streaks the member shares with the requested result: always Core; Difference when, on every link between them, the difference of each aggregate rule is unchanged and each non-numeric rule with a difference above zero has the same two values; Open when it, the requested result and every member between them have an open exception. The requested result is always Difference. Available values: Core, Difference, Open. | 
**Relation** | **string** | Where the member sits relative to the requested result: Predecessor in an earlier instance, Requested for the result itself, Successor in a later instance. Available values: Predecessor, Requested, Successor. | 

```csharp
using Lusid.Sdk.Model;
using System;

RecResult result = new RecResult();
List<string> streakTypes = new List<string>();
string relation = "relation";

RecResultStreakMember recResultStreakMemberInstance = new RecResultStreakMember(
    result: result,
    streakTypes: streakTypes,
    relation: relation);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

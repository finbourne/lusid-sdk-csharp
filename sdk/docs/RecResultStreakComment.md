# Lusid.Sdk.Model.RecResultStreakComment
The latest comment on an earlier member of a streak, with the member it was written on.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Result** | [**RecAgedResult**](RecAgedResult.md) |  | 
**StreakTypes** | **List&lt;string&gt;** | That member&#39;s streaks relative to this result: always Core, Difference if every link from that member to this result is Difference, and Open if that member is in the open sub-streak. Available values: Core, Difference, Open. | 
**Comment** | [**RecUserComment**](RecUserComment.md) |  | 

```csharp
using Lusid.Sdk.Model;
using System;

RecAgedResult result = new RecAgedResult();
List<string> streakTypes = new List<string>();
RecUserComment comment = new RecUserComment();

RecResultStreakComment recResultStreakCommentInstance = new RecResultStreakComment(
    result: result,
    streakTypes: streakTypes,
    comment: comment);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

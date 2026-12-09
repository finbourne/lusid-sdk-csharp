# Lusid.Sdk.Model.SetComplianceV3PortfolioAssignmentRequest
The V3 compliance rules to attach to a portfolio, replacing those attached to it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RuleIds** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | 

```csharp
using Lusid.Sdk.Model;
using System;

List<ResourceId> ruleIds = new List<ResourceId>();

SetComplianceV3PortfolioAssignmentRequest setComplianceV3PortfolioAssignmentRequestInstance = new SetComplianceV3PortfolioAssignmentRequest(
    ruleIds: ruleIds);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

# Lusid.Sdk.Model.UpsertComplianceRuleGroupV3Request
A request to create or update a standalone V3 compliance rule group.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | [**ResourceId**](ResourceId.md) |  | 
**Name** | **string** |  | [optional] 
**Description** | **string** |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId id = new ResourceId();
string name = "example name";
string description = "example description";

UpsertComplianceRuleGroupV3Request upsertComplianceRuleGroupV3RequestInstance = new UpsertComplianceRuleGroupV3Request(
    id: id,
    name: name,
    description: description);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

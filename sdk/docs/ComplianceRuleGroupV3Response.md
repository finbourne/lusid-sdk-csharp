# Lusid.Sdk.Model.ComplianceRuleGroupV3Response
A standalone V3 compliance rule group as returned by the API: its identity, name, description and version.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**Name** | **string** |  | [optional] 
**Description** | **string** |  | [optional] 
**VarVersion** | [**ModelVersion**](ModelVersion.md) |  | [optional] 
**Links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId? id = new ResourceId();

string name = "example name";
string description = "example description";
ModelVersion? varVersion = new ModelVersion();

List<Link> links = new List<Link>();

ComplianceRuleGroupV3Response complianceRuleGroupV3ResponseInstance = new ComplianceRuleGroupV3Response(
    id: id,
    name: name,
    description: description,
    varVersion: varVersion,
    links: links);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

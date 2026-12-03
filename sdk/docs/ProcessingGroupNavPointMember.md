# Lusid.Sdk.Model.ProcessingGroupNavPointMember
A member due at a NAV point: a fund and the code of one of its NAV types.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FundId** | [**ResourceId**](ResourceId.md) |  | [optional] 
**NavTypeCode** | **string** | The code of the fund&#39;s NAV type the member runs, always a concrete code. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

ResourceId? fundId = new ResourceId();

string navTypeCode = "example navTypeCode";

ProcessingGroupNavPointMember processingGroupNavPointMemberInstance = new ProcessingGroupNavPointMember(
    fundId: fundId,
    navTypeCode: navTypeCode);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

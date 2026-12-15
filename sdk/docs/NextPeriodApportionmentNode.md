# Lusid.Sdk.Model.NextPeriodApportionmentNode
The factors for the fund, or for one allocation group within it, under its apportionment method.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AllocationGroupCode** | **string** | The allocation group the factors split within. Absent for the fund&#39;s own factors. | [optional] 
**ApportionmentMethod** | **string** | The property key of the apportionment method the factors were calculated by. The fund&#39;s own factors are always prior NAV plus dealing. | 
**Members** | [**List&lt;NextPeriodApportionmentMember&gt;**](NextPeriodApportionmentMember.md) | Each share class&#39;s factor, with the opening NAV and dealing it comes from where the method splits by them. | 

```csharp
using Lusid.Sdk.Model;
using System;

string allocationGroupCode = "example allocationGroupCode";
string apportionmentMethod = "apportionmentMethod";
List<NextPeriodApportionmentMember> members = new List<NextPeriodApportionmentMember>();

NextPeriodApportionmentNode nextPeriodApportionmentNodeInstance = new NextPeriodApportionmentNode(
    allocationGroupCode: allocationGroupCode,
    apportionmentMethod: apportionmentMethod,
    members: members);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

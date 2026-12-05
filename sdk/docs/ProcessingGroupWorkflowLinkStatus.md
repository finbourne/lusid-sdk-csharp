# Lusid.Sdk.Model.ProcessingGroupWorkflowLinkStatus
How the launcher on a Processing Group's workflow compares with the Processing Group.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**State** | **string** | The state of the launcher that starts the Processing Group&#39;s workflow: NotLinked, WorkflowMissing, LauncherMissing, LauncherOutOfStep or InStep. | [optional] 
**Message** | **string** | A short description of the state. | [optional] 
**Differences** | **List&lt;string&gt;** | The parts of the launcher that differ from the Processing Group when it is out of step, such as its times, time zone or run-as user. | [optional] 

```csharp
using Lusid.Sdk.Model;
using System;

string state = "example state";
string message = "example message";
List<string> differences = new List<string>();

ProcessingGroupWorkflowLinkStatus processingGroupWorkflowLinkStatusInstance = new ProcessingGroupWorkflowLinkStatus(
    state: state,
    message: message,
    differences: differences);
```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

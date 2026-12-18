# Lusid.Sdk.Api.ComplianceApi

All URIs are relative to *https://fbn-prd.lusid.com/api*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**CloseComplianceBreachesV3**](ComplianceApi.md#closecompliancebreachesv3) | **POST** /api/compliance/v3/breaches/$close | [EXPERIMENTAL] CloseComplianceBreachesV3: [EXPERIMENTAL] Close V3 compliance breaches. |
| [**CreateComplianceTemplate**](ComplianceApi.md#createcompliancetemplate) | **POST** /api/compliance/templates/{scope} | [EARLY ACCESS] CreateComplianceTemplate: Create a Compliance Rule Template |
| [**DeleteComplianceRule**](ComplianceApi.md#deletecompliancerule) | **DELETE** /api/compliance/rules/{scope}/{code} | [EARLY ACCESS] DeleteComplianceRule: Delete compliance rule. |
| [**DeleteComplianceRuleGroupV3**](ComplianceApi.md#deletecompliancerulegroupv3) | **DELETE** /api/compliance/v3/rulegroups/{scope}/{code} | [EXPERIMENTAL] DeleteComplianceRuleGroupV3: [EXPERIMENTAL] Delete a V3 compliance rule group. |
| [**DeleteComplianceRuleV3**](ComplianceApi.md#deletecompliancerulev3) | **DELETE** /api/compliance/v3/rules/{scope}/{code} | [EXPERIMENTAL] DeleteComplianceRuleV3: [EXPERIMENTAL] Delete a V3 compliance rule. |
| [**DeleteComplianceTemplate**](ComplianceApi.md#deletecompliancetemplate) | **DELETE** /api/compliance/templates/{scope}/{code} | [EARLY ACCESS] DeleteComplianceTemplate: Delete a ComplianceRuleTemplate |
| [**DescribeComplianceRuleV3**](ComplianceApi.md#describecompliancerulev3) | **GET** /api/compliance/v3/rules/{scope}/{code}/$describe | [EXPERIMENTAL] DescribeComplianceRuleV3: [EXPERIMENTAL] Describe a V3 compliance rule in plain English. |
| [**GetComplianceBreachV3**](ComplianceApi.md#getcompliancebreachv3) | **GET** /api/compliance/v3/breaches/{scope}/{code} | [EXPERIMENTAL] GetComplianceBreachV3: [EXPERIMENTAL] Get a V3 compliance breach. |
| [**GetComplianceRule**](ComplianceApi.md#getcompliancerule) | **GET** /api/compliance/rules/{scope}/{code} | [EARLY ACCESS] GetComplianceRule: Get compliance rule. |
| [**GetComplianceRuleBreakdown**](ComplianceApi.md#getcompliancerulebreakdown) | **GET** /api/compliance/runs/breakdown/{runScope}/{runCode}/{ruleScope}/{ruleCode} | [EARLY ACCESS] GetComplianceRuleBreakdown: Get the position-level breakdown for a single rule of a compliance run. |
| [**GetComplianceRuleGroupV3**](ComplianceApi.md#getcompliancerulegroupv3) | **GET** /api/compliance/v3/rulegroups/{scope}/{code} | [EXPERIMENTAL] GetComplianceRuleGroupV3: [EXPERIMENTAL] Get a V3 compliance rule group. |
| [**GetComplianceRuleResult**](ComplianceApi.md#getcomplianceruleresult) | **GET** /api/compliance/runs/summary/{runScope}/{runCode}/{ruleScope}/{ruleCode} | [EARLY ACCESS] GetComplianceRuleResult: Get detailed results for a specific rule within a compliance run. |
| [**GetComplianceRuleV3**](ComplianceApi.md#getcompliancerulev3) | **GET** /api/compliance/v3/rules/{scope}/{code} | [EXPERIMENTAL] GetComplianceRuleV3: [EXPERIMENTAL] Get a V3 compliance rule. |
| [**GetComplianceRunV3**](ComplianceApi.md#getcompliancerunv3) | **GET** /api/compliance/v3/runs/{scope}/{code} | [EXPERIMENTAL] GetComplianceRunV3: [EXPERIMENTAL] Get a saved V3 compliance run. |
| [**GetComplianceRunV3RuleBreakdown**](ComplianceApi.md#getcompliancerunv3rulebreakdown) | **GET** /api/compliance/v3/runs/{runScope}/{runCode}/portfolioresults/{portfolioScope}/{portfolioCode}/rules/{ruleScope}/{ruleCode}/breakdown | [EXPERIMENTAL] GetComplianceRunV3RuleBreakdown: [EXPERIMENTAL] Get the breakdown of a V3 compliance rule for a portfolio in a run. |
| [**GetComplianceTemplate**](ComplianceApi.md#getcompliancetemplate) | **GET** /api/compliance/templates/{scope}/{code} | [EARLY ACCESS] GetComplianceTemplate: Get the requested compliance template. |
| [**GetComplianceV3PortfolioAssignment**](ComplianceApi.md#getcompliancev3portfolioassignment) | **GET** /api/compliance/v3/portfolioassignments/{portfolioScope}/{portfolioCode} | [EXPERIMENTAL] GetComplianceV3PortfolioAssignment: [EXPERIMENTAL] Get the V3 compliance rules attached to a portfolio. |
| [**GetDecoratedComplianceRunSummary**](ComplianceApi.md#getdecoratedcompliancerunsummary) | **GET** /api/compliance/runs/summary/{scope}/{code}/$decorate | [EARLY ACCESS] GetDecoratedComplianceRunSummary: Get decorated summary results for a specific compliance run. |
| [**GetFilteredDecoratedComplianceRunSummary**](ComplianceApi.md#getfiltereddecoratedcompliancerunsummary) | **POST** /api/compliance/runs/summary/$decorate | [EARLY ACCESS] GetFilteredDecoratedComplianceRunSummary: Get decorated summary results for a specific compliance run, optionally restricted to a set of portfolios or portfolio groups. |
| [**GetLatestComplianceRunV3PortfolioResult**](ComplianceApi.md#getlatestcompliancerunv3portfolioresult) | **GET** /api/compliance/v3/runs/portfolioresults/{portfolioScope}/{portfolioCode}/$latest | [EXPERIMENTAL] GetLatestComplianceRunV3PortfolioResult: [EXPERIMENTAL] Get the latest Standard pre-trade V3 compliance result for a portfolio. |
| [**ListComplianceBreachesV3**](ComplianceApi.md#listcompliancebreachesv3) | **GET** /api/compliance/v3/breaches | [EXPERIMENTAL] ListComplianceBreachesV3: [EXPERIMENTAL] List V3 compliance breaches. |
| [**ListComplianceRules**](ComplianceApi.md#listcompliancerules) | **GET** /api/compliance/rules | [EARLY ACCESS] ListComplianceRules: List compliance rules. |
| [**ListComplianceRulesV3**](ComplianceApi.md#listcompliancerulesv3) | **GET** /api/compliance/v3/rules | [EXPERIMENTAL] ListComplianceRulesV3: [EXPERIMENTAL] List V3 compliance rules. |
| [**ListComplianceRunV3PortfolioResults**](ComplianceApi.md#listcompliancerunv3portfolioresults) | **GET** /api/compliance/v3/runs/portfolioresults | [EXPERIMENTAL] ListComplianceRunV3PortfolioResults: [EXPERIMENTAL] List saved V3 compliance run portfolio results. |
| [**ListComplianceRuns**](ComplianceApi.md#listcomplianceruns) | **GET** /api/compliance/runs | [EARLY ACCESS] ListComplianceRuns: List historical compliance run identifiers. |
| [**ListComplianceRunsV3**](ComplianceApi.md#listcompliancerunsv3) | **GET** /api/compliance/v3/runs | [EXPERIMENTAL] ListComplianceRunsV3: [EXPERIMENTAL] List saved V3 compliance runs. |
| [**ListComplianceTemplates**](ComplianceApi.md#listcompliancetemplates) | **GET** /api/compliance/templates | [EARLY ACCESS] ListComplianceTemplates: List compliance templates. |
| [**ListOrderBreachHistory**](ComplianceApi.md#listorderbreachhistory) | **GET** /api/compliance/runs/breaches | [EARLY ACCESS] ListOrderBreachHistory: List Historical Order Breaches. |
| [**MarkComplianceRunV3Incomplete**](ComplianceApi.md#markcompliancerunv3incomplete) | **POST** /api/compliance/v3/runs/{scope}/{code}/$markincomplete | [EXPERIMENTAL] MarkComplianceRunV3Incomplete: [EXPERIMENTAL] Mark a stalled V3 compliance run Incomplete. |
| [**ResolveComplianceV3PortfolioRules**](ComplianceApi.md#resolvecompliancev3portfoliorules) | **GET** /api/compliance/v3/portfolioassignments/{portfolioScope}/{portfolioCode}/$resolve | [EXPERIMENTAL] ResolveComplianceV3PortfolioRules: [EXPERIMENTAL] Resolve the V3 compliance rules that apply to a portfolio. |
| [**RunCompliance**](ComplianceApi.md#runcompliance) | **POST** /api/compliance/runs | [EARLY ACCESS] RunCompliance: Run a compliance check. |
| [**RunCompliancePreview**](ComplianceApi.md#runcompliancepreview) | **POST** /api/compliance/preview/runs | [EARLY ACCESS] RunCompliancePreview: Run a compliance check. |
| [**RunComplianceV3Standard**](ComplianceApi.md#runcompliancev3standard) | **POST** /api/compliance/v3/runs/$standard | [EXPERIMENTAL] RunComplianceV3Standard: [EXPERIMENTAL] Start a Standard run of one or more individual portfolios against the V3 compliance rules  attached to each. |
| [**RunComplianceV3Test**](ComplianceApi.md#runcompliancev3test) | **POST** /api/compliance/v3/runs/$test | [EXPERIMENTAL] RunComplianceV3Test: [EXPERIMENTAL] Start a Test run of V3 compliance rules against one or more individual portfolios. |
| [**SetComplianceV3PortfolioAssignment**](ComplianceApi.md#setcompliancev3portfolioassignment) | **PUT** /api/compliance/v3/portfolioassignments/{portfolioScope}/{portfolioCode} | [EXPERIMENTAL] SetComplianceV3PortfolioAssignment: [EXPERIMENTAL] Set the V3 compliance rules attached to a portfolio. |
| [**UpdateComplianceTemplate**](ComplianceApi.md#updatecompliancetemplate) | **PUT** /api/compliance/templates/{scope}/{code} | [EARLY ACCESS] UpdateComplianceTemplate: Update a ComplianceRuleTemplate |
| [**UpsertComplianceRule**](ComplianceApi.md#upsertcompliancerule) | **POST** /api/compliance/rules | [EARLY ACCESS] UpsertComplianceRule: Upsert a compliance rule. |
| [**UpsertComplianceRuleGroupV3**](ComplianceApi.md#upsertcompliancerulegroupv3) | **POST** /api/compliance/v3/rulegroups | [EXPERIMENTAL] UpsertComplianceRuleGroupV3: [EXPERIMENTAL] Upsert a V3 compliance rule group. |
| [**UpsertComplianceRuleV3**](ComplianceApi.md#upsertcompliancerulev3) | **POST** /api/compliance/v3/rules | [EXPERIMENTAL] UpsertComplianceRuleV3: [EXPERIMENTAL] Upsert a V3 compliance rule. |
| [**UpsertComplianceRunSummary**](ComplianceApi.md#upsertcompliancerunsummary) | **POST** /api/compliance/runs/summary | [EARLY ACCESS] UpsertComplianceRunSummary: Upsert a compliance run summary. |
| [**ValidateComplianceRuleV3**](ComplianceApi.md#validatecompliancerulev3) | **POST** /api/compliance/v3/rules/$validate | [EXPERIMENTAL] ValidateComplianceRuleV3: [EXPERIMENTAL] Validate a V3 compliance rule definition. |

<a id="closecompliancebreachesv3"></a>
# **CloseComplianceBreachesV3**
> CloseComplianceBreachesV3Response CloseComplianceBreachesV3 (CloseComplianceBreachesV3Request closeComplianceBreachesV3Request)

[EXPERIMENTAL] CloseComplianceBreachesV3: [EXPERIMENTAL] Close V3 compliance breaches.

Use this endpoint to close up to 500 post-trade compliance breaches, whatever their status, with an optional  reason recorded on each. A breach that is already closed is returned as it is, with its original reason. A  breach that cannot be closed is reported in the response and does not stop the others.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var closeComplianceBreachesV3Request = new CloseComplianceBreachesV3Request(); // CloseComplianceBreachesV3Request | The breaches to close.

            try
            {
                // uncomment the below to set overrides at the request level
                // CloseComplianceBreachesV3Response result = apiInstance.CloseComplianceBreachesV3(closeComplianceBreachesV3Request, opts: opts);

                // [EXPERIMENTAL] CloseComplianceBreachesV3: [EXPERIMENTAL] Close V3 compliance breaches.
                CloseComplianceBreachesV3Response result = apiInstance.CloseComplianceBreachesV3(closeComplianceBreachesV3Request);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.CloseComplianceBreachesV3: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the CloseComplianceBreachesV3WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] CloseComplianceBreachesV3: [EXPERIMENTAL] Close V3 compliance breaches.
    ApiResponse<CloseComplianceBreachesV3Response> response = apiInstance.CloseComplianceBreachesV3WithHttpInfo(closeComplianceBreachesV3Request);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.CloseComplianceBreachesV3WithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **closeComplianceBreachesV3Request** | [**CloseComplianceBreachesV3Request**](CloseComplianceBreachesV3Request.md) | The breaches to close. |  |

### Return type

[**CloseComplianceBreachesV3Response**](CloseComplianceBreachesV3Response.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The breaches closed, and those that could not be. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="createcompliancetemplate"></a>
# **CreateComplianceTemplate**
> ComplianceRuleTemplate CreateComplianceTemplate (string scope, CreateComplianceTemplateRequest createComplianceTemplateRequest)

[EARLY ACCESS] CreateComplianceTemplate: Create a Compliance Rule Template

Use this endpoint to create a compliance template.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var scope = "scope_example";  // string | The scope of the Compliance Rule Template.
            var createComplianceTemplateRequest = new CreateComplianceTemplateRequest(); // CreateComplianceTemplateRequest | Request to create a compliance rule template.

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceRuleTemplate result = apiInstance.CreateComplianceTemplate(scope, createComplianceTemplateRequest, opts: opts);

                // [EARLY ACCESS] CreateComplianceTemplate: Create a Compliance Rule Template
                ComplianceRuleTemplate result = apiInstance.CreateComplianceTemplate(scope, createComplianceTemplateRequest);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.CreateComplianceTemplate: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the CreateComplianceTemplateWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EARLY ACCESS] CreateComplianceTemplate: Create a Compliance Rule Template
    ApiResponse<ComplianceRuleTemplate> response = apiInstance.CreateComplianceTemplateWithHttpInfo(scope, createComplianceTemplateRequest);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.CreateComplianceTemplateWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **scope** | **string** | The scope of the Compliance Rule Template. |  |
| **createComplianceTemplateRequest** | [**CreateComplianceTemplateRequest**](CreateComplianceTemplateRequest.md) | Request to create a compliance rule template. |  |

### Return type

[**ComplianceRuleTemplate**](ComplianceRuleTemplate.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | The newly created compliance rule template |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="deletecompliancerule"></a>
# **DeleteComplianceRule**
> DeletedEntityResponse DeleteComplianceRule (string scope, string code)

[EARLY ACCESS] DeleteComplianceRule: Delete compliance rule.

Use this endpoint to delete a compliance rule. The rule will be recoverable for asat times earlier than the  delete time, but will otherwise appear to have never existed.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var scope = "scope_example";  // string | The compliance rule's scope.
            var code = "code_example";  // string | The compliance rule's code.

            try
            {
                // uncomment the below to set overrides at the request level
                // DeletedEntityResponse result = apiInstance.DeleteComplianceRule(scope, code, opts: opts);

                // [EARLY ACCESS] DeleteComplianceRule: Delete compliance rule.
                DeletedEntityResponse result = apiInstance.DeleteComplianceRule(scope, code);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.DeleteComplianceRule: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the DeleteComplianceRuleWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EARLY ACCESS] DeleteComplianceRule: Delete compliance rule.
    ApiResponse<DeletedEntityResponse> response = apiInstance.DeleteComplianceRuleWithHttpInfo(scope, code);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.DeleteComplianceRuleWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **scope** | **string** | The compliance rule&#39;s scope. |  |
| **code** | **string** | The compliance rule&#39;s code. |  |

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="deletecompliancerulegroupv3"></a>
# **DeleteComplianceRuleGroupV3**
> DeletedEntityResponse DeleteComplianceRuleGroupV3 (string scope, string code)

[EXPERIMENTAL] DeleteComplianceRuleGroupV3: [EXPERIMENTAL] Delete a V3 compliance rule group.

Use this endpoint to delete a V3 compliance rule group.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var scope = "scope_example";  // string | The rule group's scope.
            var code = "code_example";  // string | The rule group's code.

            try
            {
                // uncomment the below to set overrides at the request level
                // DeletedEntityResponse result = apiInstance.DeleteComplianceRuleGroupV3(scope, code, opts: opts);

                // [EXPERIMENTAL] DeleteComplianceRuleGroupV3: [EXPERIMENTAL] Delete a V3 compliance rule group.
                DeletedEntityResponse result = apiInstance.DeleteComplianceRuleGroupV3(scope, code);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.DeleteComplianceRuleGroupV3: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the DeleteComplianceRuleGroupV3WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] DeleteComplianceRuleGroupV3: [EXPERIMENTAL] Delete a V3 compliance rule group.
    ApiResponse<DeletedEntityResponse> response = apiInstance.DeleteComplianceRuleGroupV3WithHttpInfo(scope, code);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.DeleteComplianceRuleGroupV3WithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **scope** | **string** | The rule group&#39;s scope. |  |
| **code** | **string** | The rule group&#39;s code. |  |

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The response from deleting a V3 compliance rule group. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="deletecompliancerulev3"></a>
# **DeleteComplianceRuleV3**
> DeletedEntityResponse DeleteComplianceRuleV3 (string scope, string code)

[EXPERIMENTAL] DeleteComplianceRuleV3: [EXPERIMENTAL] Delete a V3 compliance rule.

Use this endpoint to delete a V3 compliance rule.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var scope = "scope_example";  // string | The compliance rule's scope.
            var code = "code_example";  // string | The compliance rule's code.

            try
            {
                // uncomment the below to set overrides at the request level
                // DeletedEntityResponse result = apiInstance.DeleteComplianceRuleV3(scope, code, opts: opts);

                // [EXPERIMENTAL] DeleteComplianceRuleV3: [EXPERIMENTAL] Delete a V3 compliance rule.
                DeletedEntityResponse result = apiInstance.DeleteComplianceRuleV3(scope, code);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.DeleteComplianceRuleV3: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the DeleteComplianceRuleV3WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] DeleteComplianceRuleV3: [EXPERIMENTAL] Delete a V3 compliance rule.
    ApiResponse<DeletedEntityResponse> response = apiInstance.DeleteComplianceRuleV3WithHttpInfo(scope, code);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.DeleteComplianceRuleV3WithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **scope** | **string** | The compliance rule&#39;s scope. |  |
| **code** | **string** | The compliance rule&#39;s code. |  |

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The response from deleting a V3 compliance rule. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="deletecompliancetemplate"></a>
# **DeleteComplianceTemplate**
> DeletedEntityResponse DeleteComplianceTemplate (string scope, string code)

[EARLY ACCESS] DeleteComplianceTemplate: Delete a ComplianceRuleTemplate

Delete the compliance rule template uniquely defined by the scope and code.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var scope = "scope_example";  // string | The scope of the template to be deleted.
            var code = "code_example";  // string | The code of the template to be deleted.

            try
            {
                // uncomment the below to set overrides at the request level
                // DeletedEntityResponse result = apiInstance.DeleteComplianceTemplate(scope, code, opts: opts);

                // [EARLY ACCESS] DeleteComplianceTemplate: Delete a ComplianceRuleTemplate
                DeletedEntityResponse result = apiInstance.DeleteComplianceTemplate(scope, code);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.DeleteComplianceTemplate: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the DeleteComplianceTemplateWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EARLY ACCESS] DeleteComplianceTemplate: Delete a ComplianceRuleTemplate
    ApiResponse<DeletedEntityResponse> response = apiInstance.DeleteComplianceTemplateWithHttpInfo(scope, code);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.DeleteComplianceTemplateWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **scope** | **string** | The scope of the template to be deleted. |  |
| **code** | **string** | The code of the template to be deleted. |  |

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The response from deleting a compliance rule template. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="describecompliancerulev3"></a>
# **DescribeComplianceRuleV3**
> ComplianceRuleV3DescribeResponse DescribeComplianceRuleV3 (string scope, string code, DateTimeOffset? asAt = null)

[EXPERIMENTAL] DescribeComplianceRuleV3: [EXPERIMENTAL] Describe a V3 compliance rule in plain English.

Use this endpoint to retrieve a plain-English description of a V3 compliance rule as a single  sentence. The sentence is empty for a rule the generator cannot fully express.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var scope = "scope_example";  // string | The compliance rule's scope.
            var code = "code_example";  // string | The compliance rule's code.
            var asAt = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | Optional. The asAt datetime at which to retrieve the rule. Default: latest. (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceRuleV3DescribeResponse result = apiInstance.DescribeComplianceRuleV3(scope, code, asAt, opts: opts);

                // [EXPERIMENTAL] DescribeComplianceRuleV3: [EXPERIMENTAL] Describe a V3 compliance rule in plain English.
                ComplianceRuleV3DescribeResponse result = apiInstance.DescribeComplianceRuleV3(scope, code, asAt);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.DescribeComplianceRuleV3: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the DescribeComplianceRuleV3WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] DescribeComplianceRuleV3: [EXPERIMENTAL] Describe a V3 compliance rule in plain English.
    ApiResponse<ComplianceRuleV3DescribeResponse> response = apiInstance.DescribeComplianceRuleV3WithHttpInfo(scope, code, asAt);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.DescribeComplianceRuleV3WithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **scope** | **string** | The compliance rule&#39;s scope. |  |
| **code** | **string** | The compliance rule&#39;s code. |  |
| **asAt** | **DateTimeOffset?** | Optional. The asAt datetime at which to retrieve the rule. Default: latest. | [optional]  |

### Return type

[**ComplianceRuleV3DescribeResponse**](ComplianceRuleV3DescribeResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The plain-English description of the V3 compliance rule. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="getcompliancebreachv3"></a>
# **GetComplianceBreachV3**
> ComplianceBreachV3Response GetComplianceBreachV3 (string scope, string code, DateTimeOffset? asAt = null, List<string>? propertyKeys = null)

[EXPERIMENTAL] GetComplianceBreachV3: [EXPERIMENTAL] Get a V3 compliance breach.

Use this endpoint to retrieve a single post-trade compliance breach, with every run that has seen it.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var scope = "scope_example";  // string | The breach's scope.
            var code = "code_example";  // string | The breach's code.
            var asAt = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | Optional. The asAt datetime at which to retrieve the breach. Default: latest. (optional) 
            var propertyKeys = new List<string>?(); // List<string>? | Optional. A list of property keys from the 'ComplianceBreachV3' domain to decorate              onto the breach, in the format {domain}/{scope}/{code}. (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceBreachV3Response result = apiInstance.GetComplianceBreachV3(scope, code, asAt, propertyKeys, opts: opts);

                // [EXPERIMENTAL] GetComplianceBreachV3: [EXPERIMENTAL] Get a V3 compliance breach.
                ComplianceBreachV3Response result = apiInstance.GetComplianceBreachV3(scope, code, asAt, propertyKeys);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.GetComplianceBreachV3: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the GetComplianceBreachV3WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] GetComplianceBreachV3: [EXPERIMENTAL] Get a V3 compliance breach.
    ApiResponse<ComplianceBreachV3Response> response = apiInstance.GetComplianceBreachV3WithHttpInfo(scope, code, asAt, propertyKeys);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.GetComplianceBreachV3WithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **scope** | **string** | The breach&#39;s scope. |  |
| **code** | **string** | The breach&#39;s code. |  |
| **asAt** | **DateTimeOffset?** | Optional. The asAt datetime at which to retrieve the breach. Default: latest. | [optional]  |
| **propertyKeys** | [**List&lt;string&gt;?**](string.md) | Optional. A list of property keys from the &#39;ComplianceBreachV3&#39; domain to decorate              onto the breach, in the format {domain}/{scope}/{code}. | [optional]  |

### Return type

[**ComplianceBreachV3Response**](ComplianceBreachV3Response.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested V3 compliance breach. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="getcompliancerule"></a>
# **GetComplianceRule**
> ComplianceRuleResponse GetComplianceRule (string scope, string code, DateTimeOffset? asAt = null, List<string>? propertyKeys = null)

[EARLY ACCESS] GetComplianceRule: Get compliance rule.

Use this endpoint to retrieve a single compliance rule.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var scope = "scope_example";  // string | The compliance rule's scope.
            var code = "code_example";  // string | The compliance rule's code.
            var asAt = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | Optional. Asat time for query. (optional) 
            var propertyKeys = new List<string>?(); // List<string>? | A list of property keys from the 'Compliance' domain to decorate onto the rule.              These must take the format {domain}/{scope}/{code}, for example 'Compliance/live/UCITS'. (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceRuleResponse result = apiInstance.GetComplianceRule(scope, code, asAt, propertyKeys, opts: opts);

                // [EARLY ACCESS] GetComplianceRule: Get compliance rule.
                ComplianceRuleResponse result = apiInstance.GetComplianceRule(scope, code, asAt, propertyKeys);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.GetComplianceRule: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the GetComplianceRuleWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EARLY ACCESS] GetComplianceRule: Get compliance rule.
    ApiResponse<ComplianceRuleResponse> response = apiInstance.GetComplianceRuleWithHttpInfo(scope, code, asAt, propertyKeys);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.GetComplianceRuleWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **scope** | **string** | The compliance rule&#39;s scope. |  |
| **code** | **string** | The compliance rule&#39;s code. |  |
| **asAt** | **DateTimeOffset?** | Optional. Asat time for query. | [optional]  |
| **propertyKeys** | [**List&lt;string&gt;?**](string.md) | A list of property keys from the &#39;Compliance&#39; domain to decorate onto the rule.              These must take the format {domain}/{scope}/{code}, for example &#39;Compliance/live/UCITS&#39;. | [optional]  |

### Return type

[**ComplianceRuleResponse**](ComplianceRuleResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested compliance rule. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="getcompliancerulebreakdown"></a>
# **GetComplianceRuleBreakdown**
> ComplianceRuleResultV2WithContributions GetComplianceRuleBreakdown (string runScope, string runCode, string ruleScope, string ruleCode)

[EARLY ACCESS] GetComplianceRuleBreakdown: Get the position-level breakdown for a single rule of a compliance run.

Specify a run scope and code from a previously run compliance check, and the scope and code of a rule within that run, to get the per-position contributions behind that rule's breakdown groups.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var runScope = "runScope_example";  // string | Required: Run Scope.
            var runCode = "runCode_example";  // string | Required: Run Code.
            var ruleScope = "ruleScope_example";  // string | Required: Rule Scope.
            var ruleCode = "ruleCode_example";  // string | Required: Rule Code.

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceRuleResultV2WithContributions result = apiInstance.GetComplianceRuleBreakdown(runScope, runCode, ruleScope, ruleCode, opts: opts);

                // [EARLY ACCESS] GetComplianceRuleBreakdown: Get the position-level breakdown for a single rule of a compliance run.
                ComplianceRuleResultV2WithContributions result = apiInstance.GetComplianceRuleBreakdown(runScope, runCode, ruleScope, ruleCode);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.GetComplianceRuleBreakdown: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the GetComplianceRuleBreakdownWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EARLY ACCESS] GetComplianceRuleBreakdown: Get the position-level breakdown for a single rule of a compliance run.
    ApiResponse<ComplianceRuleResultV2WithContributions> response = apiInstance.GetComplianceRuleBreakdownWithHttpInfo(runScope, runCode, ruleScope, ruleCode);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.GetComplianceRuleBreakdownWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **runScope** | **string** | Required: Run Scope. |  |
| **runCode** | **string** | Required: Run Code. |  |
| **ruleScope** | **string** | Required: Rule Scope. |  |
| **ruleCode** | **string** | Required: Rule Code. |  |

### Return type

[**ComplianceRuleResultV2WithContributions**](ComplianceRuleResultV2WithContributions.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The position-level breakdown for the requested rule of a compliance run. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="getcompliancerulegroupv3"></a>
# **GetComplianceRuleGroupV3**
> ComplianceRuleGroupV3Response GetComplianceRuleGroupV3 (string scope, string code, DateTimeOffset? asAt = null)

[EXPERIMENTAL] GetComplianceRuleGroupV3: [EXPERIMENTAL] Get a V3 compliance rule group.

Use this endpoint to retrieve a single V3 compliance rule group.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var scope = "scope_example";  // string | The rule group's scope.
            var code = "code_example";  // string | The rule group's code.
            var asAt = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | Optional. The asAt datetime at which to retrieve the rule group. Default: latest. (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceRuleGroupV3Response result = apiInstance.GetComplianceRuleGroupV3(scope, code, asAt, opts: opts);

                // [EXPERIMENTAL] GetComplianceRuleGroupV3: [EXPERIMENTAL] Get a V3 compliance rule group.
                ComplianceRuleGroupV3Response result = apiInstance.GetComplianceRuleGroupV3(scope, code, asAt);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.GetComplianceRuleGroupV3: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the GetComplianceRuleGroupV3WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] GetComplianceRuleGroupV3: [EXPERIMENTAL] Get a V3 compliance rule group.
    ApiResponse<ComplianceRuleGroupV3Response> response = apiInstance.GetComplianceRuleGroupV3WithHttpInfo(scope, code, asAt);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.GetComplianceRuleGroupV3WithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **scope** | **string** | The rule group&#39;s scope. |  |
| **code** | **string** | The rule group&#39;s code. |  |
| **asAt** | **DateTimeOffset?** | Optional. The asAt datetime at which to retrieve the rule group. Default: latest. | [optional]  |

### Return type

[**ComplianceRuleGroupV3Response**](ComplianceRuleGroupV3Response.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested V3 compliance rule group. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="getcomplianceruleresult"></a>
# **GetComplianceRuleResult**
> ComplianceRuleResultV2 GetComplianceRuleResult (string runScope, string runCode, string ruleScope, string ruleCode)

[EARLY ACCESS] GetComplianceRuleResult: Get detailed results for a specific rule within a compliance run.

Specify a run scope and code from a previously run compliance check, and the scope and code of a rule within that run, to get detailed results for that rule.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var runScope = "runScope_example";  // string | Required: Run Scope.
            var runCode = "runCode_example";  // string | Required: Run Code.
            var ruleScope = "ruleScope_example";  // string | Required: Rule Scope.
            var ruleCode = "ruleCode_example";  // string | Required: Rule Code.

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceRuleResultV2 result = apiInstance.GetComplianceRuleResult(runScope, runCode, ruleScope, ruleCode, opts: opts);

                // [EARLY ACCESS] GetComplianceRuleResult: Get detailed results for a specific rule within a compliance run.
                ComplianceRuleResultV2 result = apiInstance.GetComplianceRuleResult(runScope, runCode, ruleScope, ruleCode);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.GetComplianceRuleResult: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the GetComplianceRuleResultWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EARLY ACCESS] GetComplianceRuleResult: Get detailed results for a specific rule within a compliance run.
    ApiResponse<ComplianceRuleResultV2> response = apiInstance.GetComplianceRuleResultWithHttpInfo(runScope, runCode, ruleScope, ruleCode);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.GetComplianceRuleResultWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **runScope** | **string** | Required: Run Scope. |  |
| **runCode** | **string** | Required: Run Code. |  |
| **ruleScope** | **string** | Required: Rule Scope. |  |
| **ruleCode** | **string** | Required: Rule Code. |  |

### Return type

[**ComplianceRuleResultV2**](ComplianceRuleResultV2.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested compliance run summary details for a specific rule. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="getcompliancerulev3"></a>
# **GetComplianceRuleV3**
> ComplianceRuleV3Response GetComplianceRuleV3 (string scope, string code, DateTimeOffset? asAt = null)

[EXPERIMENTAL] GetComplianceRuleV3: [EXPERIMENTAL] Get a V3 compliance rule.

Use this endpoint to retrieve a single V3 compliance rule.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var scope = "scope_example";  // string | The compliance rule's scope.
            var code = "code_example";  // string | The compliance rule's code.
            var asAt = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | Optional. The asAt datetime at which to retrieve the rule. Default: latest. (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceRuleV3Response result = apiInstance.GetComplianceRuleV3(scope, code, asAt, opts: opts);

                // [EXPERIMENTAL] GetComplianceRuleV3: [EXPERIMENTAL] Get a V3 compliance rule.
                ComplianceRuleV3Response result = apiInstance.GetComplianceRuleV3(scope, code, asAt);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.GetComplianceRuleV3: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the GetComplianceRuleV3WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] GetComplianceRuleV3: [EXPERIMENTAL] Get a V3 compliance rule.
    ApiResponse<ComplianceRuleV3Response> response = apiInstance.GetComplianceRuleV3WithHttpInfo(scope, code, asAt);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.GetComplianceRuleV3WithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **scope** | **string** | The compliance rule&#39;s scope. |  |
| **code** | **string** | The compliance rule&#39;s code. |  |
| **asAt** | **DateTimeOffset?** | Optional. The asAt datetime at which to retrieve the rule. Default: latest. | [optional]  |

### Return type

[**ComplianceRuleV3Response**](ComplianceRuleV3Response.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested V3 compliance rule. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="getcompliancerunv3"></a>
# **GetComplianceRunV3**
> ComplianceRunV3Info GetComplianceRunV3 (string scope, string code, DateTimeOffset? asAt = null)

[EXPERIMENTAL] GetComplianceRunV3: [EXPERIMENTAL] Get a saved V3 compliance run.

Use this endpoint to retrieve a saved V3 compliance run. A Running run returns the portfolio outcomes saved so  far. Only the portfolios, and their outcomes, that the caller is entitled to read are returned. List the run's  portfolio results with ListComplianceRunV3PortfolioResults, filtering on its RunId.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var scope = "scope_example";  // string | The run's scope.
            var code = "code_example";  // string | The run's code.
            var asAt = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | Optional. The asAt datetime at which to retrieve the run. Default: latest. (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceRunV3Info result = apiInstance.GetComplianceRunV3(scope, code, asAt, opts: opts);

                // [EXPERIMENTAL] GetComplianceRunV3: [EXPERIMENTAL] Get a saved V3 compliance run.
                ComplianceRunV3Info result = apiInstance.GetComplianceRunV3(scope, code, asAt);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.GetComplianceRunV3: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the GetComplianceRunV3WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] GetComplianceRunV3: [EXPERIMENTAL] Get a saved V3 compliance run.
    ApiResponse<ComplianceRunV3Info> response = apiInstance.GetComplianceRunV3WithHttpInfo(scope, code, asAt);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.GetComplianceRunV3WithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **scope** | **string** | The run&#39;s scope. |  |
| **code** | **string** | The run&#39;s code. |  |
| **asAt** | **DateTimeOffset?** | Optional. The asAt datetime at which to retrieve the run. Default: latest. | [optional]  |

### Return type

[**ComplianceRunV3Info**](ComplianceRunV3Info.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The saved V3 compliance run. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="getcompliancerunv3rulebreakdown"></a>
# **GetComplianceRunV3RuleBreakdown**
> ComplianceRunV3RuleBreakdown GetComplianceRunV3RuleBreakdown (string runScope, string runCode, string portfolioScope, string portfolioCode, string ruleScope, string ruleCode, string? groupKey = null, bool? includeExcluded = null)

[EXPERIMENTAL] GetComplianceRunV3RuleBreakdown: [EXPERIMENTAL] Get the breakdown of a V3 compliance rule for a portfolio in a run.

Use this endpoint to see what one rule did for one portfolio in a run: each group with its value, its limits and  the items in it, what each item contributed, and each item the rule left out and why. Every group and item has a  plain-English sentence explaining it. Supply groupKey to see one group only, and includeExcluded=false to leave  out the excluded items. A run saved before breakdowns were recorded, or a portfolio that errored, has no  breakdown. The caller must be entitled to read the portfolio, its result, the rule and the properties the rule read.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var runScope = "runScope_example";  // string | The run's scope.
            var runCode = "runCode_example";  // string | The run's code.
            var portfolioScope = "portfolioScope_example";  // string | The portfolio's scope.
            var portfolioCode = "portfolioCode_example";  // string | The portfolio's code.
            var ruleScope = "ruleScope_example";  // string | The rule's scope.
            var ruleCode = "ruleCode_example";  // string | The rule's code.
            var groupKey = "groupKey_example";  // string? | Optional. Only this group, as the portfolio result's groupKey names it. Excluded items are then left out. (optional) 
            var includeExcluded = true;  // bool? | Optional. Whether to include the items the rule left out. Default: true. (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceRunV3RuleBreakdown result = apiInstance.GetComplianceRunV3RuleBreakdown(runScope, runCode, portfolioScope, portfolioCode, ruleScope, ruleCode, groupKey, includeExcluded, opts: opts);

                // [EXPERIMENTAL] GetComplianceRunV3RuleBreakdown: [EXPERIMENTAL] Get the breakdown of a V3 compliance rule for a portfolio in a run.
                ComplianceRunV3RuleBreakdown result = apiInstance.GetComplianceRunV3RuleBreakdown(runScope, runCode, portfolioScope, portfolioCode, ruleScope, ruleCode, groupKey, includeExcluded);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.GetComplianceRunV3RuleBreakdown: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the GetComplianceRunV3RuleBreakdownWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] GetComplianceRunV3RuleBreakdown: [EXPERIMENTAL] Get the breakdown of a V3 compliance rule for a portfolio in a run.
    ApiResponse<ComplianceRunV3RuleBreakdown> response = apiInstance.GetComplianceRunV3RuleBreakdownWithHttpInfo(runScope, runCode, portfolioScope, portfolioCode, ruleScope, ruleCode, groupKey, includeExcluded);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.GetComplianceRunV3RuleBreakdownWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **runScope** | **string** | The run&#39;s scope. |  |
| **runCode** | **string** | The run&#39;s code. |  |
| **portfolioScope** | **string** | The portfolio&#39;s scope. |  |
| **portfolioCode** | **string** | The portfolio&#39;s code. |  |
| **ruleScope** | **string** | The rule&#39;s scope. |  |
| **ruleCode** | **string** | The rule&#39;s code. |  |
| **groupKey** | **string?** | Optional. Only this group, as the portfolio result&#39;s groupKey names it. Excluded items are then left out. | [optional]  |
| **includeExcluded** | **bool?** | Optional. Whether to include the items the rule left out. Default: true. | [optional]  |

### Return type

[**ComplianceRunV3RuleBreakdown**](ComplianceRunV3RuleBreakdown.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The breakdown of the rule for the portfolio in the run. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="getcompliancetemplate"></a>
# **GetComplianceTemplate**
> ComplianceTemplate GetComplianceTemplate (string scope, string code, DateTimeOffset? asAt = null)

[EARLY ACCESS] GetComplianceTemplate: Get the requested compliance template.

Use this endpoint to fetch a specific compliance template.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var scope = "scope_example";  // string | Scope of TemplateID
            var code = "code_example";  // string | Code of TemplateID
            var asAt = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | Optional. The time at which to get results from. Default : latest (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceTemplate result = apiInstance.GetComplianceTemplate(scope, code, asAt, opts: opts);

                // [EARLY ACCESS] GetComplianceTemplate: Get the requested compliance template.
                ComplianceTemplate result = apiInstance.GetComplianceTemplate(scope, code, asAt);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.GetComplianceTemplate: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the GetComplianceTemplateWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EARLY ACCESS] GetComplianceTemplate: Get the requested compliance template.
    ApiResponse<ComplianceTemplate> response = apiInstance.GetComplianceTemplateWithHttpInfo(scope, code, asAt);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.GetComplianceTemplateWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **scope** | **string** | Scope of TemplateID |  |
| **code** | **string** | Code of TemplateID |  |
| **asAt** | **DateTimeOffset?** | Optional. The time at which to get results from. Default : latest | [optional]  |

### Return type

[**ComplianceTemplate**](ComplianceTemplate.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested compliance template. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="getcompliancev3portfolioassignment"></a>
# **GetComplianceV3PortfolioAssignment**
> ComplianceV3PortfolioAssignmentResponse GetComplianceV3PortfolioAssignment (string portfolioScope, string portfolioCode, DateTimeOffset? asAt = null)

[EXPERIMENTAL] GetComplianceV3PortfolioAssignment: [EXPERIMENTAL] Get the V3 compliance rules attached to a portfolio.

Use this endpoint to retrieve the ids of the V3 compliance rules attached to a portfolio. The caller must be  entitled to read the portfolio.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var portfolioScope = "portfolioScope_example";  // string | The portfolio's scope.
            var portfolioCode = "portfolioCode_example";  // string | The portfolio's code.
            var asAt = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | Optional. The asAt datetime at which to retrieve the attached rules. Default: latest. (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceV3PortfolioAssignmentResponse result = apiInstance.GetComplianceV3PortfolioAssignment(portfolioScope, portfolioCode, asAt, opts: opts);

                // [EXPERIMENTAL] GetComplianceV3PortfolioAssignment: [EXPERIMENTAL] Get the V3 compliance rules attached to a portfolio.
                ComplianceV3PortfolioAssignmentResponse result = apiInstance.GetComplianceV3PortfolioAssignment(portfolioScope, portfolioCode, asAt);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.GetComplianceV3PortfolioAssignment: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the GetComplianceV3PortfolioAssignmentWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] GetComplianceV3PortfolioAssignment: [EXPERIMENTAL] Get the V3 compliance rules attached to a portfolio.
    ApiResponse<ComplianceV3PortfolioAssignmentResponse> response = apiInstance.GetComplianceV3PortfolioAssignmentWithHttpInfo(portfolioScope, portfolioCode, asAt);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.GetComplianceV3PortfolioAssignmentWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **portfolioScope** | **string** | The portfolio&#39;s scope. |  |
| **portfolioCode** | **string** | The portfolio&#39;s code. |  |
| **asAt** | **DateTimeOffset?** | Optional. The asAt datetime at which to retrieve the attached rules. Default: latest. | [optional]  |

### Return type

[**ComplianceV3PortfolioAssignmentResponse**](ComplianceV3PortfolioAssignmentResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The V3 compliance rules attached to the portfolio. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="getdecoratedcompliancerunsummary"></a>
# **GetDecoratedComplianceRunSummary**
> DecoratedComplianceRunSummary GetDecoratedComplianceRunSummary (string scope, string code, List<string>? propertyKeys = null)

[EARLY ACCESS] GetDecoratedComplianceRunSummary: Get decorated summary results for a specific compliance run.

Specify a run scope and code from a previously run compliance check to get an overview of result details.  portfolioResultsAvailable says whether the run recorded per-portfolio results; to get them, use  GetFilteredDecoratedComplianceRunSummary with includePortfolioResults.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var scope = "scope_example";  // string | Required: Run Scope.
            var code = "code_example";  // string | Required: Run Code.
            var propertyKeys = new List<string>?(); // List<string>? | A list of property keys from the 'Compliance' domain to decorate onto each rule result.              These must take the format {domain}/{scope}/{code}, for example 'Compliance/live/UCITS'. (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // DecoratedComplianceRunSummary result = apiInstance.GetDecoratedComplianceRunSummary(scope, code, propertyKeys, opts: opts);

                // [EARLY ACCESS] GetDecoratedComplianceRunSummary: Get decorated summary results for a specific compliance run.
                DecoratedComplianceRunSummary result = apiInstance.GetDecoratedComplianceRunSummary(scope, code, propertyKeys);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.GetDecoratedComplianceRunSummary: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the GetDecoratedComplianceRunSummaryWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EARLY ACCESS] GetDecoratedComplianceRunSummary: Get decorated summary results for a specific compliance run.
    ApiResponse<DecoratedComplianceRunSummary> response = apiInstance.GetDecoratedComplianceRunSummaryWithHttpInfo(scope, code, propertyKeys);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.GetDecoratedComplianceRunSummaryWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **scope** | **string** | Required: Run Scope. |  |
| **code** | **string** | Required: Run Code. |  |
| **propertyKeys** | [**List&lt;string&gt;?**](string.md) | A list of property keys from the &#39;Compliance&#39; domain to decorate onto each rule result.              These must take the format {domain}/{scope}/{code}, for example &#39;Compliance/live/UCITS&#39;. | [optional]  |

### Return type

[**DecoratedComplianceRunSummary**](DecoratedComplianceRunSummary.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested compliance run details. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="getfiltereddecoratedcompliancerunsummary"></a>
# **GetFilteredDecoratedComplianceRunSummary**
> DecoratedComplianceRunSummary GetFilteredDecoratedComplianceRunSummary (DecoratedComplianceRunSummaryRequest? decoratedComplianceRunSummaryRequest = null)

[EARLY ACCESS] GetFilteredDecoratedComplianceRunSummary: Get decorated summary results for a specific compliance run, optionally restricted to a set of portfolios or portfolio groups.

Specify a run scope and code from a previously run compliance check to get an overview of result details.  Supply an optional list of portfolios and/or portfolio groups to return only the rule results for them;  portfolio groups are expanded to their member portfolios (including nested groups). An empty or omitted list  returns the full, unfiltered summary.  For a run that records per-portfolio results (portfolioResultsAvailable is true), a rule is kept when it was  assigned to or measured on a filtered portfolio, whatever its status. For an earlier run, a rule is kept when a  filtered portfolio is among its affected portfolios.  Set includePortfolioResults to return each rule's status for every portfolio it was assigned to in  portfolioResults, limited to the filtered portfolios when the request filters. It is left out otherwise, as it  grows with the number of rules and portfolios.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var decoratedComplianceRunSummaryRequest = new DecoratedComplianceRunSummaryRequest?(); // DecoratedComplianceRunSummaryRequest? | The run to summarise, the optional portfolio/portfolio-group filter, and the property keys to decorate. (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // DecoratedComplianceRunSummary result = apiInstance.GetFilteredDecoratedComplianceRunSummary(decoratedComplianceRunSummaryRequest, opts: opts);

                // [EARLY ACCESS] GetFilteredDecoratedComplianceRunSummary: Get decorated summary results for a specific compliance run, optionally restricted to a set of portfolios or portfolio groups.
                DecoratedComplianceRunSummary result = apiInstance.GetFilteredDecoratedComplianceRunSummary(decoratedComplianceRunSummaryRequest);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.GetFilteredDecoratedComplianceRunSummary: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the GetFilteredDecoratedComplianceRunSummaryWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EARLY ACCESS] GetFilteredDecoratedComplianceRunSummary: Get decorated summary results for a specific compliance run, optionally restricted to a set of portfolios or portfolio groups.
    ApiResponse<DecoratedComplianceRunSummary> response = apiInstance.GetFilteredDecoratedComplianceRunSummaryWithHttpInfo(decoratedComplianceRunSummaryRequest);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.GetFilteredDecoratedComplianceRunSummaryWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **decoratedComplianceRunSummaryRequest** | [**DecoratedComplianceRunSummaryRequest?**](DecoratedComplianceRunSummaryRequest?.md) | The run to summarise, the optional portfolio/portfolio-group filter, and the property keys to decorate. | [optional]  |

### Return type

[**DecoratedComplianceRunSummary**](DecoratedComplianceRunSummary.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested compliance run details. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="getlatestcompliancerunv3portfolioresult"></a>
# **GetLatestComplianceRunV3PortfolioResult**
> ComplianceRunV3PortfolioResultInfo GetLatestComplianceRunV3PortfolioResult (string portfolioScope, string portfolioCode, DateTimeOffset? asAt = null, DateTimeOffset? instigatedFrom = null, DateTimeOffset? instigatedTo = null)

[EXPERIMENTAL] GetLatestComplianceRunV3PortfolioResult: [EXPERIMENTAL] Get the latest Standard pre-trade V3 compliance result for a portfolio.

Use this endpoint to retrieve a portfolio's most recently instigated saved result of a Standard pre-trade run.  Test and post-trade runs are ignored. Supply instigatedFrom and instigatedTo to bound when the run was started.  The caller must be entitled to read both the portfolio and its results.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var portfolioScope = "portfolioScope_example";  // string | The portfolio's scope.
            var portfolioCode = "portfolioCode_example";  // string | The portfolio's code.
            var asAt = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | Optional. The asAt datetime at which to retrieve the result. Default: latest. (optional) 
            var instigatedFrom = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | Optional. Only consider runs started at or after this datetime. (optional) 
            var instigatedTo = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | Optional. Only consider runs started at or before this datetime. (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceRunV3PortfolioResultInfo result = apiInstance.GetLatestComplianceRunV3PortfolioResult(portfolioScope, portfolioCode, asAt, instigatedFrom, instigatedTo, opts: opts);

                // [EXPERIMENTAL] GetLatestComplianceRunV3PortfolioResult: [EXPERIMENTAL] Get the latest Standard pre-trade V3 compliance result for a portfolio.
                ComplianceRunV3PortfolioResultInfo result = apiInstance.GetLatestComplianceRunV3PortfolioResult(portfolioScope, portfolioCode, asAt, instigatedFrom, instigatedTo);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.GetLatestComplianceRunV3PortfolioResult: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the GetLatestComplianceRunV3PortfolioResultWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] GetLatestComplianceRunV3PortfolioResult: [EXPERIMENTAL] Get the latest Standard pre-trade V3 compliance result for a portfolio.
    ApiResponse<ComplianceRunV3PortfolioResultInfo> response = apiInstance.GetLatestComplianceRunV3PortfolioResultWithHttpInfo(portfolioScope, portfolioCode, asAt, instigatedFrom, instigatedTo);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.GetLatestComplianceRunV3PortfolioResultWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **portfolioScope** | **string** | The portfolio&#39;s scope. |  |
| **portfolioCode** | **string** | The portfolio&#39;s code. |  |
| **asAt** | **DateTimeOffset?** | Optional. The asAt datetime at which to retrieve the result. Default: latest. | [optional]  |
| **instigatedFrom** | **DateTimeOffset?** | Optional. Only consider runs started at or after this datetime. | [optional]  |
| **instigatedTo** | **DateTimeOffset?** | Optional. Only consider runs started at or before this datetime. | [optional]  |

### Return type

[**ComplianceRunV3PortfolioResultInfo**](ComplianceRunV3PortfolioResultInfo.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The portfolio&#39;s latest Standard pre-trade V3 compliance result. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="listcompliancebreachesv3"></a>
# **ListComplianceBreachesV3**
> PagedResourceListOfComplianceBreachV3Response ListComplianceBreachesV3 (DateTimeOffset? asAt = null, bool? includeClosed = null, DateTimeOffset? fromEffectiveAt = null, DateTimeOffset? toEffectiveAt = null, string? page = null, List<string>? sortBy = null, int? limit = null, string? filter = null, List<string>? propertyKeys = null)

[EXPERIMENTAL] ListComplianceBreachesV3: [EXPERIMENTAL] List V3 compliance breaches.

Use this endpoint to list the post-trade compliance breaches in the client's scopes, with every run that has  seen each one. Closed breaches are left out unless includeClosed is true. Supports pagination.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var asAt = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | Optional. The asAt datetime at which to list the breaches. Default: latest. (optional) 
            var includeClosed = false;  // bool? | Optional. Whether to include closed breaches. Default: false. (optional)  (default to false)
            var fromEffectiveAt = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | Optional. Only breaches first raised at or after this datetime. (optional) 
            var toEffectiveAt = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | Optional. Only breaches first raised at or before this datetime. (optional) 
            var page = "page_example";  // string? | Optional. The pagination token from a previous call. If supplied, asAt, includeClosed,              fromEffectiveAt, toEffectiveAt, filter and sortBy must be the same as on the original request. (optional) 
            var sortBy = new List<string>?(); // List<string>? | Optional. A list of field names to sort by, each suffixed by \" ASC\" or \" DESC\". (optional) 
            var limit = 56;  // int? | Optional. When paginating, limit the number of returned results to this many. (optional) 
            var filter = "filter_example";  // string? | Optional. Expression to filter the result set, for example on portfolioId, ruleId,              status or type. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid. (optional) 
            var propertyKeys = new List<string>?(); // List<string>? | Optional. A list of property keys from the 'ComplianceBreachV3' domain to decorate              onto each breach, in the format {domain}/{scope}/{code}. They are not carried in the pagination token, so must              be supplied again with each page. (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // PagedResourceListOfComplianceBreachV3Response result = apiInstance.ListComplianceBreachesV3(asAt, includeClosed, fromEffectiveAt, toEffectiveAt, page, sortBy, limit, filter, propertyKeys, opts: opts);

                // [EXPERIMENTAL] ListComplianceBreachesV3: [EXPERIMENTAL] List V3 compliance breaches.
                PagedResourceListOfComplianceBreachV3Response result = apiInstance.ListComplianceBreachesV3(asAt, includeClosed, fromEffectiveAt, toEffectiveAt, page, sortBy, limit, filter, propertyKeys);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.ListComplianceBreachesV3: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the ListComplianceBreachesV3WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] ListComplianceBreachesV3: [EXPERIMENTAL] List V3 compliance breaches.
    ApiResponse<PagedResourceListOfComplianceBreachV3Response> response = apiInstance.ListComplianceBreachesV3WithHttpInfo(asAt, includeClosed, fromEffectiveAt, toEffectiveAt, page, sortBy, limit, filter, propertyKeys);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.ListComplianceBreachesV3WithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **asAt** | **DateTimeOffset?** | Optional. The asAt datetime at which to list the breaches. Default: latest. | [optional]  |
| **includeClosed** | **bool?** | Optional. Whether to include closed breaches. Default: false. | [optional] [default to false] |
| **fromEffectiveAt** | **DateTimeOffset?** | Optional. Only breaches first raised at or after this datetime. | [optional]  |
| **toEffectiveAt** | **DateTimeOffset?** | Optional. Only breaches first raised at or before this datetime. | [optional]  |
| **page** | **string?** | Optional. The pagination token from a previous call. If supplied, asAt, includeClosed,              fromEffectiveAt, toEffectiveAt, filter and sortBy must be the same as on the original request. | [optional]  |
| **sortBy** | [**List&lt;string&gt;?**](string.md) | Optional. A list of field names to sort by, each suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot;. | [optional]  |
| **limit** | **int?** | Optional. When paginating, limit the number of returned results to this many. | [optional]  |
| **filter** | **string?** | Optional. Expression to filter the result set, for example on portfolioId, ruleId,              status or type. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid. | [optional]  |
| **propertyKeys** | [**List&lt;string&gt;?**](string.md) | Optional. A list of property keys from the &#39;ComplianceBreachV3&#39; domain to decorate              onto each breach, in the format {domain}/{scope}/{code}. They are not carried in the pagination token, so must              be supplied again with each page. | [optional]  |

### Return type

[**PagedResourceListOfComplianceBreachV3Response**](PagedResourceListOfComplianceBreachV3Response.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The list of V3 compliance breaches. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="listcompliancerules"></a>
# **ListComplianceRules**
> PagedResourceListOfComplianceRuleResponse ListComplianceRules (DateTimeOffset? asAt = null, string? page = null, int? limit = null, string? filter = null, List<string>? propertyKeys = null)

[EARLY ACCESS] ListComplianceRules: List compliance rules.

Use this endpoint to retrieve all compliance rules, or a subset defined by an optional filter.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var asAt = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | Optional. Asat time. (optional) 
            var page = "page_example";  // string? | Optional. Pagination token. (optional) 
            var limit = 56;  // int? | Optional. Entries per page. (optional) 
            var filter = "filter_example";  // string? | Optional. Filter. (optional) 
            var propertyKeys = new List<string>?(); // List<string>? | A list of property keys from the 'Compliance' domain to decorate onto each rule.              These must take the format {domain}/{scope}/{code}, for example 'Compliance/live/UCITS'. If not provided will return all the entitled properties for each rule. (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // PagedResourceListOfComplianceRuleResponse result = apiInstance.ListComplianceRules(asAt, page, limit, filter, propertyKeys, opts: opts);

                // [EARLY ACCESS] ListComplianceRules: List compliance rules.
                PagedResourceListOfComplianceRuleResponse result = apiInstance.ListComplianceRules(asAt, page, limit, filter, propertyKeys);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.ListComplianceRules: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the ListComplianceRulesWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EARLY ACCESS] ListComplianceRules: List compliance rules.
    ApiResponse<PagedResourceListOfComplianceRuleResponse> response = apiInstance.ListComplianceRulesWithHttpInfo(asAt, page, limit, filter, propertyKeys);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.ListComplianceRulesWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **asAt** | **DateTimeOffset?** | Optional. Asat time. | [optional]  |
| **page** | **string?** | Optional. Pagination token. | [optional]  |
| **limit** | **int?** | Optional. Entries per page. | [optional]  |
| **filter** | **string?** | Optional. Filter. | [optional]  |
| **propertyKeys** | [**List&lt;string&gt;?**](string.md) | A list of property keys from the &#39;Compliance&#39; domain to decorate onto each rule.              These must take the format {domain}/{scope}/{code}, for example &#39;Compliance/live/UCITS&#39;. If not provided will return all the entitled properties for each rule. | [optional]  |

### Return type

[**PagedResourceListOfComplianceRuleResponse**](PagedResourceListOfComplianceRuleResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The list of compliance rules. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="listcompliancerulesv3"></a>
# **ListComplianceRulesV3**
> PagedResourceListOfComplianceRuleV3Response ListComplianceRulesV3 (DateTimeOffset? asAt = null, string? page = null, int? limit = null, string? filter = null, List<string>? sortBy = null)

[EXPERIMENTAL] ListComplianceRulesV3: [EXPERIMENTAL] List V3 compliance rules.

Use this endpoint to retrieve the V3 compliance rules in the client's scopes.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var asAt = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | Optional. The asAt datetime at which to list rules. Default: latest. (optional) 
            var page = "page_example";  // string? | Optional. The pagination token from a previous call. (optional) 
            var limit = 56;  // int? | Optional. When paginating, limit the number of returned results to this many. (optional) 
            var filter = "filter_example";  // string? | Not yet supported on this experimental endpoint; supplying a filter returns a 400. (optional) 
            var sortBy = new List<string>?(); // List<string>? | Optional. A list of field names to sort by, each suffixed by \"ASC\" or \"DESC\". (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // PagedResourceListOfComplianceRuleV3Response result = apiInstance.ListComplianceRulesV3(asAt, page, limit, filter, sortBy, opts: opts);

                // [EXPERIMENTAL] ListComplianceRulesV3: [EXPERIMENTAL] List V3 compliance rules.
                PagedResourceListOfComplianceRuleV3Response result = apiInstance.ListComplianceRulesV3(asAt, page, limit, filter, sortBy);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.ListComplianceRulesV3: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the ListComplianceRulesV3WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] ListComplianceRulesV3: [EXPERIMENTAL] List V3 compliance rules.
    ApiResponse<PagedResourceListOfComplianceRuleV3Response> response = apiInstance.ListComplianceRulesV3WithHttpInfo(asAt, page, limit, filter, sortBy);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.ListComplianceRulesV3WithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **asAt** | **DateTimeOffset?** | Optional. The asAt datetime at which to list rules. Default: latest. | [optional]  |
| **page** | **string?** | Optional. The pagination token from a previous call. | [optional]  |
| **limit** | **int?** | Optional. When paginating, limit the number of returned results to this many. | [optional]  |
| **filter** | **string?** | Not yet supported on this experimental endpoint; supplying a filter returns a 400. | [optional]  |
| **sortBy** | [**List&lt;string&gt;?**](string.md) | Optional. A list of field names to sort by, each suffixed by \&quot;ASC\&quot; or \&quot;DESC\&quot;. | [optional]  |

### Return type

[**PagedResourceListOfComplianceRuleV3Response**](PagedResourceListOfComplianceRuleV3Response.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The list of V3 compliance rules. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="listcompliancerunv3portfolioresults"></a>
# **ListComplianceRunV3PortfolioResults**
> PagedResourceListOfComplianceRunV3PortfolioResultInfo ListComplianceRunV3PortfolioResults (DateTimeOffset? asAt = null, string? page = null, int? limit = null, string? filter = null, List<string>? sortBy = null)

[EXPERIMENTAL] ListComplianceRunV3PortfolioResults: [EXPERIMENTAL] List saved V3 compliance run portfolio results.

Use this endpoint to list saved V3 compliance run portfolio results across runs, newest first by default. Only  the results the caller is entitled to read, of portfolios the caller is entitled to read, are returned.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var asAt = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | Optional. The asAt datetime at which to list the results. Default: latest. (optional) 
            var page = "page_example";  // string? | Optional. The pagination token from a previous call. (optional) 
            var limit = 56;  // int? | Optional. When paginating, limit the number of returned results to this many. (optional) 
            var filter = "filter_example";  // string? | Optional. Expression to filter the results on RunId, PortfolioId, RunType, Schedule, Outcome,              EvaluationEffectiveAt, EvaluationAsAt, InstigatedAt or Id. (optional) 
            var sortBy = new List<string>?(); // List<string>? | Optional. A list of field names to sort by, each suffixed by \"ASC\" or \"DESC\". Default: InstigatedAt DESC. (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // PagedResourceListOfComplianceRunV3PortfolioResultInfo result = apiInstance.ListComplianceRunV3PortfolioResults(asAt, page, limit, filter, sortBy, opts: opts);

                // [EXPERIMENTAL] ListComplianceRunV3PortfolioResults: [EXPERIMENTAL] List saved V3 compliance run portfolio results.
                PagedResourceListOfComplianceRunV3PortfolioResultInfo result = apiInstance.ListComplianceRunV3PortfolioResults(asAt, page, limit, filter, sortBy);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.ListComplianceRunV3PortfolioResults: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the ListComplianceRunV3PortfolioResultsWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] ListComplianceRunV3PortfolioResults: [EXPERIMENTAL] List saved V3 compliance run portfolio results.
    ApiResponse<PagedResourceListOfComplianceRunV3PortfolioResultInfo> response = apiInstance.ListComplianceRunV3PortfolioResultsWithHttpInfo(asAt, page, limit, filter, sortBy);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.ListComplianceRunV3PortfolioResultsWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **asAt** | **DateTimeOffset?** | Optional. The asAt datetime at which to list the results. Default: latest. | [optional]  |
| **page** | **string?** | Optional. The pagination token from a previous call. | [optional]  |
| **limit** | **int?** | Optional. When paginating, limit the number of returned results to this many. | [optional]  |
| **filter** | **string?** | Optional. Expression to filter the results on RunId, PortfolioId, RunType, Schedule, Outcome,              EvaluationEffectiveAt, EvaluationAsAt, InstigatedAt or Id. | [optional]  |
| **sortBy** | [**List&lt;string&gt;?**](string.md) | Optional. A list of field names to sort by, each suffixed by \&quot;ASC\&quot; or \&quot;DESC\&quot;. Default: InstigatedAt DESC. | [optional]  |

### Return type

[**PagedResourceListOfComplianceRunV3PortfolioResultInfo**](PagedResourceListOfComplianceRunV3PortfolioResultInfo.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The list of saved V3 compliance run portfolio results. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="listcomplianceruns"></a>
# **ListComplianceRuns**
> PagedResourceListOfComplianceRunInfoV2 ListComplianceRuns (DateTimeOffset? asAt = null, string? page = null, int? limit = null, string? filter = null, List<string>? sortBy = null)

[EARLY ACCESS] ListComplianceRuns: List historical compliance run identifiers.

Lists RunIds of prior compliance runs, or a subset with a filter.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var asAt = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | Optional. The time at which to get results from. Default : latest (optional) 
            var page = "page_example";  // string? | Optional. The pagination token to use to continue listing compliance runs from a previous call to list compliance runs.              This value is returned from the previous call. If a pagination token is provided the sortBy, filter, and asAt fields              must not have changed since the original request. (optional) 
            var limit = 56;  // int? | Optional. When paginating, limit the number of returned results to this many. (optional) 
            var filter = "filter_example";  // string? | Optional. Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid. (optional) 
            var sortBy = new List<string>?(); // List<string>? | Optional. A list of field names to sort by, each suffixed by \"ASC\" or \"DESC\" (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // PagedResourceListOfComplianceRunInfoV2 result = apiInstance.ListComplianceRuns(asAt, page, limit, filter, sortBy, opts: opts);

                // [EARLY ACCESS] ListComplianceRuns: List historical compliance run identifiers.
                PagedResourceListOfComplianceRunInfoV2 result = apiInstance.ListComplianceRuns(asAt, page, limit, filter, sortBy);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.ListComplianceRuns: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the ListComplianceRunsWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EARLY ACCESS] ListComplianceRuns: List historical compliance run identifiers.
    ApiResponse<PagedResourceListOfComplianceRunInfoV2> response = apiInstance.ListComplianceRunsWithHttpInfo(asAt, page, limit, filter, sortBy);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.ListComplianceRunsWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **asAt** | **DateTimeOffset?** | Optional. The time at which to get results from. Default : latest | [optional]  |
| **page** | **string?** | Optional. The pagination token to use to continue listing compliance runs from a previous call to list compliance runs.              This value is returned from the previous call. If a pagination token is provided the sortBy, filter, and asAt fields              must not have changed since the original request. | [optional]  |
| **limit** | **int?** | Optional. When paginating, limit the number of returned results to this many. | [optional]  |
| **filter** | **string?** | Optional. Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid. | [optional]  |
| **sortBy** | [**List&lt;string&gt;?**](string.md) | Optional. A list of field names to sort by, each suffixed by \&quot;ASC\&quot; or \&quot;DESC\&quot; | [optional]  |

### Return type

[**PagedResourceListOfComplianceRunInfoV2**](PagedResourceListOfComplianceRunInfoV2.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | List of previous compliance RunIds |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="listcompliancerunsv3"></a>
# **ListComplianceRunsV3**
> PagedResourceListOfComplianceRunV3Info ListComplianceRunsV3 (DateTimeOffset? asAt = null, string? page = null, int? limit = null, string? filter = null, List<string>? sortBy = null, string? portfolioScope = null, string? portfolioCode = null)

[EXPERIMENTAL] ListComplianceRunsV3: [EXPERIMENTAL] List saved V3 compliance runs.

Use this endpoint to list saved V3 compliance runs, newest first by default. Each run shows only the portfolios,  and their outcomes, that the caller is entitled to read. Supply both portfolioScope and portfolioCode to list  only the runs that cover that portfolio, which returns none if the caller is not entitled to read the portfolio;  filter on Status as well to find its in-progress runs.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var asAt = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | Optional. The asAt datetime at which to list the runs. Default: latest. (optional) 
            var page = "page_example";  // string? | Optional. The pagination token from a previous call. (optional) 
            var limit = 56;  // int? | Optional. When paginating, limit the number of returned results to this many. (optional) 
            var filter = "filter_example";  // string? | Optional. Expression to filter the runs on RunType, Schedule, Status, InstigatedBy,              EvaluationEffectiveAt, EvaluationAsAt, InstigatedAt, CompletedAt or Id. (optional) 
            var sortBy = new List<string>?(); // List<string>? | Optional. A list of field names to sort by, each suffixed by \"ASC\" or \"DESC\". Default: InstigatedAt DESC. (optional) 
            var portfolioScope = "portfolioScope_example";  // string? | Optional. With portfolioCode, list only the runs that cover this portfolio. (optional) 
            var portfolioCode = "portfolioCode_example";  // string? | Optional. With portfolioScope, list only the runs that cover this portfolio. (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // PagedResourceListOfComplianceRunV3Info result = apiInstance.ListComplianceRunsV3(asAt, page, limit, filter, sortBy, portfolioScope, portfolioCode, opts: opts);

                // [EXPERIMENTAL] ListComplianceRunsV3: [EXPERIMENTAL] List saved V3 compliance runs.
                PagedResourceListOfComplianceRunV3Info result = apiInstance.ListComplianceRunsV3(asAt, page, limit, filter, sortBy, portfolioScope, portfolioCode);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.ListComplianceRunsV3: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the ListComplianceRunsV3WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] ListComplianceRunsV3: [EXPERIMENTAL] List saved V3 compliance runs.
    ApiResponse<PagedResourceListOfComplianceRunV3Info> response = apiInstance.ListComplianceRunsV3WithHttpInfo(asAt, page, limit, filter, sortBy, portfolioScope, portfolioCode);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.ListComplianceRunsV3WithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **asAt** | **DateTimeOffset?** | Optional. The asAt datetime at which to list the runs. Default: latest. | [optional]  |
| **page** | **string?** | Optional. The pagination token from a previous call. | [optional]  |
| **limit** | **int?** | Optional. When paginating, limit the number of returned results to this many. | [optional]  |
| **filter** | **string?** | Optional. Expression to filter the runs on RunType, Schedule, Status, InstigatedBy,              EvaluationEffectiveAt, EvaluationAsAt, InstigatedAt, CompletedAt or Id. | [optional]  |
| **sortBy** | [**List&lt;string&gt;?**](string.md) | Optional. A list of field names to sort by, each suffixed by \&quot;ASC\&quot; or \&quot;DESC\&quot;. Default: InstigatedAt DESC. | [optional]  |
| **portfolioScope** | **string?** | Optional. With portfolioCode, list only the runs that cover this portfolio. | [optional]  |
| **portfolioCode** | **string?** | Optional. With portfolioScope, list only the runs that cover this portfolio. | [optional]  |

### Return type

[**PagedResourceListOfComplianceRunV3Info**](PagedResourceListOfComplianceRunV3Info.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The list of saved V3 compliance runs. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="listcompliancetemplates"></a>
# **ListComplianceTemplates**
> PagedResourceListOfComplianceTemplate ListComplianceTemplates (DateTimeOffset? asAt = null, string? page = null, int? limit = null, string? filter = null)

[EARLY ACCESS] ListComplianceTemplates: List compliance templates.

Use this endpoint to fetch a list of all available compliance template ids, or a subset using a filter.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var asAt = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | Optional. The time at which to get results from. Default : latest (optional) 
            var page = "page_example";  // string? | Optional. The pagination token to use to continue listing compliance runs from a previous call to list compliance runs.              This value is returned from the previous call. If a pagination token is provided the sortBy, filter, and asAt fields              must not have changed since the original request. (optional) 
            var limit = 56;  // int? | Optional. When paginating, limit the number of returned results to this many. (optional) 
            var filter = "filter_example";  // string? | Optional. Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid. (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // PagedResourceListOfComplianceTemplate result = apiInstance.ListComplianceTemplates(asAt, page, limit, filter, opts: opts);

                // [EARLY ACCESS] ListComplianceTemplates: List compliance templates.
                PagedResourceListOfComplianceTemplate result = apiInstance.ListComplianceTemplates(asAt, page, limit, filter);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.ListComplianceTemplates: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the ListComplianceTemplatesWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EARLY ACCESS] ListComplianceTemplates: List compliance templates.
    ApiResponse<PagedResourceListOfComplianceTemplate> response = apiInstance.ListComplianceTemplatesWithHttpInfo(asAt, page, limit, filter);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.ListComplianceTemplatesWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **asAt** | **DateTimeOffset?** | Optional. The time at which to get results from. Default : latest | [optional]  |
| **page** | **string?** | Optional. The pagination token to use to continue listing compliance runs from a previous call to list compliance runs.              This value is returned from the previous call. If a pagination token is provided the sortBy, filter, and asAt fields              must not have changed since the original request. | [optional]  |
| **limit** | **int?** | Optional. When paginating, limit the number of returned results to this many. | [optional]  |
| **filter** | **string?** | Optional. Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid. | [optional]  |

### Return type

[**PagedResourceListOfComplianceTemplate**](PagedResourceListOfComplianceTemplate.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The list of compliance templates available. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="listorderbreachhistory"></a>
# **ListOrderBreachHistory**
> PagedResourceListOfOrderBreachHistory ListOrderBreachHistory (DateTimeOffset? asAt = null, string? page = null, int? limit = null, string? filter = null, List<string>? sortBy = null)

[EARLY ACCESS] ListOrderBreachHistory: List Historical Order Breaches.

Lists Order Ids and Run Ids of prior compliance runs, with the breached Rules Ids specified, or a subset with a filter.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var asAt = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | Optional. The time at which to get results from. Default : latest (optional) 
            var page = "page_example";  // string? | Optional. The pagination token to use to continue listing historical order breaches from a previous call to list historical order breaches.              This value is returned from the previous call. If a pagination token is provided the sortBy, filter, and asAt fields              must not have changed since the original request. (optional) 
            var limit = 56;  // int? | Optional. When paginating, limit the number of returned results to this many. (optional) 
            var filter = "filter_example";  // string? | Optional. Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid. (optional) 
            var sortBy = new List<string>?(); // List<string>? | Optional. A list of field names to sort by, each suffixed by \"ASC\" or \"DESC\" (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // PagedResourceListOfOrderBreachHistory result = apiInstance.ListOrderBreachHistory(asAt, page, limit, filter, sortBy, opts: opts);

                // [EARLY ACCESS] ListOrderBreachHistory: List Historical Order Breaches.
                PagedResourceListOfOrderBreachHistory result = apiInstance.ListOrderBreachHistory(asAt, page, limit, filter, sortBy);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.ListOrderBreachHistory: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the ListOrderBreachHistoryWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EARLY ACCESS] ListOrderBreachHistory: List Historical Order Breaches.
    ApiResponse<PagedResourceListOfOrderBreachHistory> response = apiInstance.ListOrderBreachHistoryWithHttpInfo(asAt, page, limit, filter, sortBy);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.ListOrderBreachHistoryWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **asAt** | **DateTimeOffset?** | Optional. The time at which to get results from. Default : latest | [optional]  |
| **page** | **string?** | Optional. The pagination token to use to continue listing historical order breaches from a previous call to list historical order breaches.              This value is returned from the previous call. If a pagination token is provided the sortBy, filter, and asAt fields              must not have changed since the original request. | [optional]  |
| **limit** | **int?** | Optional. When paginating, limit the number of returned results to this many. | [optional]  |
| **filter** | **string?** | Optional. Expression to filter the result set. Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid. | [optional]  |
| **sortBy** | [**List&lt;string&gt;?**](string.md) | Optional. A list of field names to sort by, each suffixed by \&quot;ASC\&quot; or \&quot;DESC\&quot; | [optional]  |

### Return type

[**PagedResourceListOfOrderBreachHistory**](PagedResourceListOfOrderBreachHistory.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | List of previous order breaches |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="markcompliancerunv3incomplete"></a>
# **MarkComplianceRunV3Incomplete**
> ComplianceRunV3Info MarkComplianceRunV3Incomplete (string scope, string code, MarkComplianceRunV3IncompleteRequest markComplianceRunV3IncompleteRequest)

[EXPERIMENTAL] MarkComplianceRunV3Incomplete: [EXPERIMENTAL] Mark a stalled V3 compliance run Incomplete.

Use this endpoint to end a Pending or Running run that is no longer being evaluated, recording why. The results  saved for it are kept, and its portfolio outcomes show which portfolios finished. A run that has already ended  is refused.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var scope = "scope_example";  // string | The run's scope.
            var code = "code_example";  // string | The run's code.
            var markComplianceRunV3IncompleteRequest = new MarkComplianceRunV3IncompleteRequest(); // MarkComplianceRunV3IncompleteRequest | Why the run is marked Incomplete.

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceRunV3Info result = apiInstance.MarkComplianceRunV3Incomplete(scope, code, markComplianceRunV3IncompleteRequest, opts: opts);

                // [EXPERIMENTAL] MarkComplianceRunV3Incomplete: [EXPERIMENTAL] Mark a stalled V3 compliance run Incomplete.
                ComplianceRunV3Info result = apiInstance.MarkComplianceRunV3Incomplete(scope, code, markComplianceRunV3IncompleteRequest);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.MarkComplianceRunV3Incomplete: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the MarkComplianceRunV3IncompleteWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] MarkComplianceRunV3Incomplete: [EXPERIMENTAL] Mark a stalled V3 compliance run Incomplete.
    ApiResponse<ComplianceRunV3Info> response = apiInstance.MarkComplianceRunV3IncompleteWithHttpInfo(scope, code, markComplianceRunV3IncompleteRequest);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.MarkComplianceRunV3IncompleteWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **scope** | **string** | The run&#39;s scope. |  |
| **code** | **string** | The run&#39;s code. |  |
| **markComplianceRunV3IncompleteRequest** | [**MarkComplianceRunV3IncompleteRequest**](MarkComplianceRunV3IncompleteRequest.md) | Why the run is marked Incomplete. |  |

### Return type

[**ComplianceRunV3Info**](ComplianceRunV3Info.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The run, marked Incomplete. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="resolvecompliancev3portfoliorules"></a>
# **ResolveComplianceV3PortfolioRules**
> ComplianceV3ResolvedPortfolioRulesResponse ResolveComplianceV3PortfolioRules (string portfolioScope, string portfolioCode, DateTimeOffset? asAt = null)

[EXPERIMENTAL] ResolveComplianceV3PortfolioRules: [EXPERIMENTAL] Resolve the V3 compliance rules that apply to a portfolio.

Use this endpoint to retrieve each V3 compliance rule that applies to a portfolio, once, with its definition and  how it came to apply. A rule attached to the portfolio that no longer exists is left out. The caller must be  entitled to read the portfolio.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var portfolioScope = "portfolioScope_example";  // string | The portfolio's scope.
            var portfolioCode = "portfolioCode_example";  // string | The portfolio's code.
            var asAt = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | Optional. The asAt datetime at which to resolve the rules. Default: latest. (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceV3ResolvedPortfolioRulesResponse result = apiInstance.ResolveComplianceV3PortfolioRules(portfolioScope, portfolioCode, asAt, opts: opts);

                // [EXPERIMENTAL] ResolveComplianceV3PortfolioRules: [EXPERIMENTAL] Resolve the V3 compliance rules that apply to a portfolio.
                ComplianceV3ResolvedPortfolioRulesResponse result = apiInstance.ResolveComplianceV3PortfolioRules(portfolioScope, portfolioCode, asAt);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.ResolveComplianceV3PortfolioRules: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the ResolveComplianceV3PortfolioRulesWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] ResolveComplianceV3PortfolioRules: [EXPERIMENTAL] Resolve the V3 compliance rules that apply to a portfolio.
    ApiResponse<ComplianceV3ResolvedPortfolioRulesResponse> response = apiInstance.ResolveComplianceV3PortfolioRulesWithHttpInfo(portfolioScope, portfolioCode, asAt);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.ResolveComplianceV3PortfolioRulesWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **portfolioScope** | **string** | The portfolio&#39;s scope. |  |
| **portfolioCode** | **string** | The portfolio&#39;s code. |  |
| **asAt** | **DateTimeOffset?** | Optional. The asAt datetime at which to resolve the rules. Default: latest. | [optional]  |

### Return type

[**ComplianceV3ResolvedPortfolioRulesResponse**](ComplianceV3ResolvedPortfolioRulesResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The V3 compliance rules that apply to the portfolio. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="runcompliance"></a>
# **RunCompliance**
> ComplianceRunInfoV2 RunCompliance (string runScope, string ruleScope, bool isPreTrade, string recipeIdScope, string recipeIdCode)

[EARLY ACCESS] RunCompliance: Run a compliance check.

Use this endpoint to run a compliance check using rules from a specific scope.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var runScope = "runScope_example";  // string | Required: Scope to save the run results in.
            var ruleScope = "ruleScope_example";  // string | Required: Scope from which to select rules to be run.
            var isPreTrade = true;  // bool | Required: Boolean flag indicating if a run should be PreTrade (Including orders). For post-trade only, set to false
            var recipeIdScope = "recipeIdScope_example";  // string | Required: the scope of the recipe to be used
            var recipeIdCode = "recipeIdCode_example";  // string | Required: The code of the recipe to be used. If left blank, the default recipe will be used.

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceRunInfoV2 result = apiInstance.RunCompliance(runScope, ruleScope, isPreTrade, recipeIdScope, recipeIdCode, opts: opts);

                // [EARLY ACCESS] RunCompliance: Run a compliance check.
                ComplianceRunInfoV2 result = apiInstance.RunCompliance(runScope, ruleScope, isPreTrade, recipeIdScope, recipeIdCode);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.RunCompliance: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the RunComplianceWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EARLY ACCESS] RunCompliance: Run a compliance check.
    ApiResponse<ComplianceRunInfoV2> response = apiInstance.RunComplianceWithHttpInfo(runScope, ruleScope, isPreTrade, recipeIdScope, recipeIdCode);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.RunComplianceWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **runScope** | **string** | Required: Scope to save the run results in. |  |
| **ruleScope** | **string** | Required: Scope from which to select rules to be run. |  |
| **isPreTrade** | **bool** | Required: Boolean flag indicating if a run should be PreTrade (Including orders). For post-trade only, set to false |  |
| **recipeIdScope** | **string** | Required: the scope of the recipe to be used |  |
| **recipeIdCode** | **string** | Required: The code of the recipe to be used. If left blank, the default recipe will be used. |  |

### Return type

[**ComplianceRunInfoV2**](ComplianceRunInfoV2.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The identifying information of a compliance run |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="runcompliancepreview"></a>
# **RunCompliancePreview**
> ComplianceRunInfoV2 RunCompliancePreview (string runScope, string ruleScope, string recipeIdScope, string recipeIdCode, ComplianceRunConfiguration? complianceRunConfiguration = null)

[EARLY ACCESS] RunCompliancePreview: Run a compliance check.

Use this endpoint to run a compliance check using rules from a specific scope.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var runScope = "runScope_example";  // string | Required: Scope to save the run results in.
            var ruleScope = "ruleScope_example";  // string | Required: Scope from which to select rules to be run.
            var recipeIdScope = "recipeIdScope_example";  // string | Required: the scope of the recipe to be used
            var recipeIdCode = "recipeIdCode_example";  // string | Required: The code of the recipe to be used. If left blank, the default recipe will be used.
            var complianceRunConfiguration = new ComplianceRunConfiguration?(); // ComplianceRunConfiguration? | Configuration options for the compliance run. (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceRunInfoV2 result = apiInstance.RunCompliancePreview(runScope, ruleScope, recipeIdScope, recipeIdCode, complianceRunConfiguration, opts: opts);

                // [EARLY ACCESS] RunCompliancePreview: Run a compliance check.
                ComplianceRunInfoV2 result = apiInstance.RunCompliancePreview(runScope, ruleScope, recipeIdScope, recipeIdCode, complianceRunConfiguration);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.RunCompliancePreview: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the RunCompliancePreviewWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EARLY ACCESS] RunCompliancePreview: Run a compliance check.
    ApiResponse<ComplianceRunInfoV2> response = apiInstance.RunCompliancePreviewWithHttpInfo(runScope, ruleScope, recipeIdScope, recipeIdCode, complianceRunConfiguration);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.RunCompliancePreviewWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **runScope** | **string** | Required: Scope to save the run results in. |  |
| **ruleScope** | **string** | Required: Scope from which to select rules to be run. |  |
| **recipeIdScope** | **string** | Required: the scope of the recipe to be used |  |
| **recipeIdCode** | **string** | Required: The code of the recipe to be used. If left blank, the default recipe will be used. |  |
| **complianceRunConfiguration** | [**ComplianceRunConfiguration?**](ComplianceRunConfiguration?.md) | Configuration options for the compliance run. | [optional]  |

### Return type

[**ComplianceRunInfoV2**](ComplianceRunInfoV2.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The identifying information of a compliance run |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="runcompliancev3standard"></a>
# **RunComplianceV3Standard**
> ComplianceRunV3Info RunComplianceV3Standard (RunStandardComplianceV3Request runStandardComplianceV3Request)

[EXPERIMENTAL] RunComplianceV3Standard: [EXPERIMENTAL] Start a Standard run of one or more individual portfolios against the V3 compliance rules  attached to each.

Use this endpoint to evaluate each of one or more individual portfolios on its own against the V3 compliance  rules attached to it at the evaluation asAt, valuing holdings with the supplied recipe. The Schedule picks a  pre-trade run, which includes each portfolio's live order flow, or a post-trade run, and only the rules whose  schedule includes it are evaluated. An attached rule that is not active is skipped. A portfolio with no rules  attached gets a Success result with no rule results. The run is saved Pending and evaluated in the background:  poll GetComplianceRunV3 for its progress, and list each portfolio's result with  ListComplianceRunV3PortfolioResults as it is saved. A portfolio whose attached rules cannot be read gets an  Errored result and the others carry on. A post-trade run with neither EvaluationEffectiveAt nor EvaluationAsAt  given raises and updates the portfolios' breaches; any other run leaves them as they are.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var runStandardComplianceV3Request = new RunStandardComplianceV3Request(); // RunStandardComplianceV3Request | The portfolios to run, the recipe, the schedule, and optionally the run's scope and the              datetimes to evaluate at.

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceRunV3Info result = apiInstance.RunComplianceV3Standard(runStandardComplianceV3Request, opts: opts);

                // [EXPERIMENTAL] RunComplianceV3Standard: [EXPERIMENTAL] Start a Standard run of one or more individual portfolios against the V3 compliance rules  attached to each.
                ComplianceRunV3Info result = apiInstance.RunComplianceV3Standard(runStandardComplianceV3Request);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.RunComplianceV3Standard: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the RunComplianceV3StandardWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] RunComplianceV3Standard: [EXPERIMENTAL] Start a Standard run of one or more individual portfolios against the V3 compliance rules  attached to each.
    ApiResponse<ComplianceRunV3Info> response = apiInstance.RunComplianceV3StandardWithHttpInfo(runStandardComplianceV3Request);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.RunComplianceV3StandardWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **runStandardComplianceV3Request** | [**RunStandardComplianceV3Request**](RunStandardComplianceV3Request.md) | The portfolios to run, the recipe, the schedule, and optionally the run&#39;s scope and the              datetimes to evaluate at. |  |

### Return type

[**ComplianceRunV3Info**](ComplianceRunV3Info.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | The run as created, Pending. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="runcompliancev3test"></a>
# **RunComplianceV3Test**
> ComplianceRunV3Info RunComplianceV3Test (RunComplianceV3Request runComplianceV3Request)

[EXPERIMENTAL] RunComplianceV3Test: [EXPERIMENTAL] Start a Test run of V3 compliance rules against one or more individual portfolios.

Use this endpoint to evaluate one or more V3 compliance rules against one or more individual portfolios, each  evaluated on its own, valuing holdings with the supplied recipe. The Schedule picks a pre-trade run, which  includes each portfolio's live order flow, or a post-trade run, and only the rules whose schedule includes it are  evaluated. The run is saved Pending and evaluated in the background: poll GetComplianceRunV3 for its progress,  and list each portfolio's result with ListComplianceRunV3PortfolioResults as it is saved. A Test run never reads  the portfolios' attached rules, raises no breach and affects no order.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var runComplianceV3Request = new RunComplianceV3Request(); // RunComplianceV3Request | The rules and portfolios to run, the recipe, the schedule, and optionally the run's scope              and the datetimes to evaluate at.

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceRunV3Info result = apiInstance.RunComplianceV3Test(runComplianceV3Request, opts: opts);

                // [EXPERIMENTAL] RunComplianceV3Test: [EXPERIMENTAL] Start a Test run of V3 compliance rules against one or more individual portfolios.
                ComplianceRunV3Info result = apiInstance.RunComplianceV3Test(runComplianceV3Request);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.RunComplianceV3Test: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the RunComplianceV3TestWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] RunComplianceV3Test: [EXPERIMENTAL] Start a Test run of V3 compliance rules against one or more individual portfolios.
    ApiResponse<ComplianceRunV3Info> response = apiInstance.RunComplianceV3TestWithHttpInfo(runComplianceV3Request);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.RunComplianceV3TestWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **runComplianceV3Request** | [**RunComplianceV3Request**](RunComplianceV3Request.md) | The rules and portfolios to run, the recipe, the schedule, and optionally the run&#39;s scope              and the datetimes to evaluate at. |  |

### Return type

[**ComplianceRunV3Info**](ComplianceRunV3Info.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | The run as created, Pending. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="setcompliancev3portfolioassignment"></a>
# **SetComplianceV3PortfolioAssignment**
> ComplianceV3PortfolioAssignmentResponse SetComplianceV3PortfolioAssignment (string portfolioScope, string portfolioCode, SetComplianceV3PortfolioAssignmentRequest setComplianceV3PortfolioAssignmentRequest)

[EXPERIMENTAL] SetComplianceV3PortfolioAssignment: [EXPERIMENTAL] Set the V3 compliance rules attached to a portfolio.

Use this endpoint to replace the V3 compliance rules attached to a portfolio with the rules given. An empty list  detaches them all. Every rule must exist. The caller must be entitled to update the portfolio.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var portfolioScope = "portfolioScope_example";  // string | The portfolio's scope.
            var portfolioCode = "portfolioCode_example";  // string | The portfolio's code.
            var setComplianceV3PortfolioAssignmentRequest = new SetComplianceV3PortfolioAssignmentRequest(); // SetComplianceV3PortfolioAssignmentRequest | The rules to attach to the portfolio.

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceV3PortfolioAssignmentResponse result = apiInstance.SetComplianceV3PortfolioAssignment(portfolioScope, portfolioCode, setComplianceV3PortfolioAssignmentRequest, opts: opts);

                // [EXPERIMENTAL] SetComplianceV3PortfolioAssignment: [EXPERIMENTAL] Set the V3 compliance rules attached to a portfolio.
                ComplianceV3PortfolioAssignmentResponse result = apiInstance.SetComplianceV3PortfolioAssignment(portfolioScope, portfolioCode, setComplianceV3PortfolioAssignmentRequest);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.SetComplianceV3PortfolioAssignment: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the SetComplianceV3PortfolioAssignmentWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] SetComplianceV3PortfolioAssignment: [EXPERIMENTAL] Set the V3 compliance rules attached to a portfolio.
    ApiResponse<ComplianceV3PortfolioAssignmentResponse> response = apiInstance.SetComplianceV3PortfolioAssignmentWithHttpInfo(portfolioScope, portfolioCode, setComplianceV3PortfolioAssignmentRequest);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.SetComplianceV3PortfolioAssignmentWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **portfolioScope** | **string** | The portfolio&#39;s scope. |  |
| **portfolioCode** | **string** | The portfolio&#39;s code. |  |
| **setComplianceV3PortfolioAssignmentRequest** | [**SetComplianceV3PortfolioAssignmentRequest**](SetComplianceV3PortfolioAssignmentRequest.md) | The rules to attach to the portfolio. |  |

### Return type

[**ComplianceV3PortfolioAssignmentResponse**](ComplianceV3PortfolioAssignmentResponse.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The V3 compliance rules now attached to the portfolio. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="updatecompliancetemplate"></a>
# **UpdateComplianceTemplate**
> ComplianceRuleTemplate UpdateComplianceTemplate (string scope, string code, UpdateComplianceTemplateRequest updateComplianceTemplateRequest)

[EARLY ACCESS] UpdateComplianceTemplate: Update a ComplianceRuleTemplate

Use this endpoint to update a specified compliance template.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var scope = "scope_example";  // string | The scope of the Compliance Rule Template.
            var code = "code_example";  // string | The code of the Compliance Rule Template.
            var updateComplianceTemplateRequest = new UpdateComplianceTemplateRequest(); // UpdateComplianceTemplateRequest | Request to update a compliance rule template.

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceRuleTemplate result = apiInstance.UpdateComplianceTemplate(scope, code, updateComplianceTemplateRequest, opts: opts);

                // [EARLY ACCESS] UpdateComplianceTemplate: Update a ComplianceRuleTemplate
                ComplianceRuleTemplate result = apiInstance.UpdateComplianceTemplate(scope, code, updateComplianceTemplateRequest);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.UpdateComplianceTemplate: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the UpdateComplianceTemplateWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EARLY ACCESS] UpdateComplianceTemplate: Update a ComplianceRuleTemplate
    ApiResponse<ComplianceRuleTemplate> response = apiInstance.UpdateComplianceTemplateWithHttpInfo(scope, code, updateComplianceTemplateRequest);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.UpdateComplianceTemplateWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **scope** | **string** | The scope of the Compliance Rule Template. |  |
| **code** | **string** | The code of the Compliance Rule Template. |  |
| **updateComplianceTemplateRequest** | [**UpdateComplianceTemplateRequest**](UpdateComplianceTemplateRequest.md) | Request to update a compliance rule template. |  |

### Return type

[**ComplianceRuleTemplate**](ComplianceRuleTemplate.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The updated compliance rule template |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="upsertcompliancerule"></a>
# **UpsertComplianceRule**
> ComplianceRuleResponse UpsertComplianceRule (UpsertComplianceRuleRequest? upsertComplianceRuleRequest = null)

[EARLY ACCESS] UpsertComplianceRule: Upsert a compliance rule.

Use this endpoint to upsert a single compliance rule. The template and variation specified must already  exist, as must the portfolio group. The parameters passed must match those required by the template variation.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var upsertComplianceRuleRequest = new UpsertComplianceRuleRequest?(); // UpsertComplianceRuleRequest? |  (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceRuleResponse result = apiInstance.UpsertComplianceRule(upsertComplianceRuleRequest, opts: opts);

                // [EARLY ACCESS] UpsertComplianceRule: Upsert a compliance rule.
                ComplianceRuleResponse result = apiInstance.UpsertComplianceRule(upsertComplianceRuleRequest);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.UpsertComplianceRule: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the UpsertComplianceRuleWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EARLY ACCESS] UpsertComplianceRule: Upsert a compliance rule.
    ApiResponse<ComplianceRuleResponse> response = apiInstance.UpsertComplianceRuleWithHttpInfo(upsertComplianceRuleRequest);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.UpsertComplianceRuleWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **upsertComplianceRuleRequest** | [**UpsertComplianceRuleRequest?**](UpsertComplianceRuleRequest?.md) |  | [optional]  |

### Return type

[**ComplianceRuleResponse**](ComplianceRuleResponse.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The upserted compliance rule. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="upsertcompliancerulegroupv3"></a>
# **UpsertComplianceRuleGroupV3**
> ComplianceRuleGroupV3Response UpsertComplianceRuleGroupV3 (UpsertComplianceRuleGroupV3Request? upsertComplianceRuleGroupV3Request = null)

[EXPERIMENTAL] UpsertComplianceRuleGroupV3: [EXPERIMENTAL] Upsert a V3 compliance rule group.

Use this endpoint to create or update a single V3 compliance rule group.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var upsertComplianceRuleGroupV3Request = new UpsertComplianceRuleGroupV3Request?(); // UpsertComplianceRuleGroupV3Request? |  (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceRuleGroupV3Response result = apiInstance.UpsertComplianceRuleGroupV3(upsertComplianceRuleGroupV3Request, opts: opts);

                // [EXPERIMENTAL] UpsertComplianceRuleGroupV3: [EXPERIMENTAL] Upsert a V3 compliance rule group.
                ComplianceRuleGroupV3Response result = apiInstance.UpsertComplianceRuleGroupV3(upsertComplianceRuleGroupV3Request);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.UpsertComplianceRuleGroupV3: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the UpsertComplianceRuleGroupV3WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] UpsertComplianceRuleGroupV3: [EXPERIMENTAL] Upsert a V3 compliance rule group.
    ApiResponse<ComplianceRuleGroupV3Response> response = apiInstance.UpsertComplianceRuleGroupV3WithHttpInfo(upsertComplianceRuleGroupV3Request);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.UpsertComplianceRuleGroupV3WithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **upsertComplianceRuleGroupV3Request** | [**UpsertComplianceRuleGroupV3Request?**](UpsertComplianceRuleGroupV3Request?.md) |  | [optional]  |

### Return type

[**ComplianceRuleGroupV3Response**](ComplianceRuleGroupV3Response.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The upserted V3 compliance rule group. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="upsertcompliancerulev3"></a>
# **UpsertComplianceRuleV3**
> ComplianceRuleV3Response UpsertComplianceRuleV3 (UpsertComplianceRuleV3Request? upsertComplianceRuleV3Request = null)

[EXPERIMENTAL] UpsertComplianceRuleV3: [EXPERIMENTAL] Upsert a V3 compliance rule.

Use this endpoint to create or update a single V3 compliance rule. The rule's own record fully  describes what it checks.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var upsertComplianceRuleV3Request = new UpsertComplianceRuleV3Request?(); // UpsertComplianceRuleV3Request? |  (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceRuleV3Response result = apiInstance.UpsertComplianceRuleV3(upsertComplianceRuleV3Request, opts: opts);

                // [EXPERIMENTAL] UpsertComplianceRuleV3: [EXPERIMENTAL] Upsert a V3 compliance rule.
                ComplianceRuleV3Response result = apiInstance.UpsertComplianceRuleV3(upsertComplianceRuleV3Request);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.UpsertComplianceRuleV3: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the UpsertComplianceRuleV3WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] UpsertComplianceRuleV3: [EXPERIMENTAL] Upsert a V3 compliance rule.
    ApiResponse<ComplianceRuleV3Response> response = apiInstance.UpsertComplianceRuleV3WithHttpInfo(upsertComplianceRuleV3Request);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.UpsertComplianceRuleV3WithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **upsertComplianceRuleV3Request** | [**UpsertComplianceRuleV3Request?**](UpsertComplianceRuleV3Request?.md) |  | [optional]  |

### Return type

[**ComplianceRuleV3Response**](ComplianceRuleV3Response.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The upserted V3 compliance rule. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="upsertcompliancerunsummary"></a>
# **UpsertComplianceRunSummary**
> UpsertComplianceRunSummaryResult UpsertComplianceRunSummary (UpsertComplianceRunSummaryRequest? upsertComplianceRunSummaryRequest = null)

[EARLY ACCESS] UpsertComplianceRunSummary: Upsert a compliance run summary.

Use this endpoint to upsert a compliance run result summary.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var upsertComplianceRunSummaryRequest = new UpsertComplianceRunSummaryRequest?(); // UpsertComplianceRunSummaryRequest? |  (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // UpsertComplianceRunSummaryResult result = apiInstance.UpsertComplianceRunSummary(upsertComplianceRunSummaryRequest, opts: opts);

                // [EARLY ACCESS] UpsertComplianceRunSummary: Upsert a compliance run summary.
                UpsertComplianceRunSummaryResult result = apiInstance.UpsertComplianceRunSummary(upsertComplianceRunSummaryRequest);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.UpsertComplianceRunSummary: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the UpsertComplianceRunSummaryWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EARLY ACCESS] UpsertComplianceRunSummary: Upsert a compliance run summary.
    ApiResponse<UpsertComplianceRunSummaryResult> response = apiInstance.UpsertComplianceRunSummaryWithHttpInfo(upsertComplianceRunSummaryRequest);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.UpsertComplianceRunSummaryWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **upsertComplianceRunSummaryRequest** | [**UpsertComplianceRunSummaryRequest?**](UpsertComplianceRunSummaryRequest?.md) |  | [optional]  |

### Return type

[**UpsertComplianceRunSummaryResult**](UpsertComplianceRunSummaryResult.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The upserted compliance run summary. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="validatecompliancerulev3"></a>
# **ValidateComplianceRuleV3**
> ComplianceRuleV3Response ValidateComplianceRuleV3 (UpsertComplianceRuleV3Request? upsertComplianceRuleV3Request = null)

[EXPERIMENTAL] ValidateComplianceRuleV3: [EXPERIMENTAL] Validate a V3 compliance rule definition.

Use this endpoint to validate a V3 compliance rule definition against the vocabulary and its  referenced reference lists without persisting it. A validation failure returns a 400.

### Example
```csharp
using System.Collections.Generic;
using Lusid.Sdk.Api;
using Lusid.Sdk.Client;
using Lusid.Sdk.Extensions;
using Lusid.Sdk.Model;
using Newtonsoft.Json;

namespace Examples
{
    public static class Program
    {
        public static void Main()
        {
            var secretsFilename = "secrets.json";
            var path = Path.Combine(Directory.GetCurrentDirectory(), secretsFilename);
            // Replace with the relevant values
            File.WriteAllText(
                path, 
                @"{
                    ""api"": {
                        ""tokenUrl"": ""<your-token-url>"",
                        ""lusidUrl"": ""https://<your-domain>.lusid.com/api"",
                        ""username"": ""<your-username>"",
                        ""password"": ""<your-password>"",
                        ""clientId"": ""<your-client-id>"",
                        ""clientSecret"": ""<your-client-secret>""
                    }
                }");

            // uncomment the below to use configuration overrides
            // var opts = new ConfigurationOptions();
            // opts.TimeoutMs = 30_000;

            // uncomment the below to use an api factory with overrides
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<ComplianceApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<ComplianceApi>();
            var upsertComplianceRuleV3Request = new UpsertComplianceRuleV3Request?(); // UpsertComplianceRuleV3Request? |  (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // ComplianceRuleV3Response result = apiInstance.ValidateComplianceRuleV3(upsertComplianceRuleV3Request, opts: opts);

                // [EXPERIMENTAL] ValidateComplianceRuleV3: [EXPERIMENTAL] Validate a V3 compliance rule definition.
                ComplianceRuleV3Response result = apiInstance.ValidateComplianceRuleV3(upsertComplianceRuleV3Request);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling ComplianceApi.ValidateComplianceRuleV3: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the ValidateComplianceRuleV3WithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EXPERIMENTAL] ValidateComplianceRuleV3: [EXPERIMENTAL] Validate a V3 compliance rule definition.
    ApiResponse<ComplianceRuleV3Response> response = apiInstance.ValidateComplianceRuleV3WithHttpInfo(upsertComplianceRuleV3Request);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling ComplianceApi.ValidateComplianceRuleV3WithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **upsertComplianceRuleV3Request** | [**UpsertComplianceRuleV3Request?**](UpsertComplianceRuleV3Request?.md) |  | [optional]  |

### Return type

[**ComplianceRuleV3Response**](ComplianceRuleV3Response.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The validated V3 compliance rule definition. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


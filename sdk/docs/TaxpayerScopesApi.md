# Lusid.Sdk.Api.TaxpayerScopesApi

All URIs are relative to *https://fbn-prd.lusid.com/api*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**DeleteTaxpayerScope**](TaxpayerScopesApi.md#deletetaxpayerscope) | **DELETE** /api/taxpayerscopes/{scope}/{code} | [EARLY ACCESS] DeleteTaxpayerScope: Delete a Taxpayer Scope. |
| [**GetTaxpayerScope**](TaxpayerScopesApi.md#gettaxpayerscope) | **GET** /api/taxpayerscopes/{scope}/{code} | [EARLY ACCESS] GetTaxpayerScope: Get a Taxpayer Scope. |
| [**ListTaxpayerScopes**](TaxpayerScopesApi.md#listtaxpayerscopes) | **GET** /api/taxpayerscopes | [EARLY ACCESS] ListTaxpayerScopes: List Taxpayer Scopes. |
| [**UpsertTaxpayerScope**](TaxpayerScopesApi.md#upserttaxpayerscope) | **PUT** /api/taxpayerscopes/{scope}/{code} | [EARLY ACCESS] UpsertTaxpayerScope: Upsert a Taxpayer Scope. |

<a id="deletetaxpayerscope"></a>
# **DeleteTaxpayerScope**
> DeletedEntityResponse DeleteTaxpayerScope (string scope, string code, DateTimeOrCutLabel? effectiveAt = null)

[EARLY ACCESS] DeleteTaxpayerScope: Delete a Taxpayer Scope.

Delete a Taxpayer Scope from the given effective datetime. It remains retrievable at earlier effective datetimes.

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
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<TaxpayerScopesApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<TaxpayerScopesApi>();
            var scope = "scope_example";  // string | The scope of the Taxpayer Scope to be deleted.
            var code = "code_example";  // string | The code of the Taxpayer Scope to be deleted. Together with the scope this uniquely identifies the Taxpayer Scope.
            var effectiveAt = "effectiveAt_example";  // DateTimeOrCutLabel? | The effective datetime or cut label from which the Taxpayer Scope is deleted. Defaults to the current LUSID system datetime if not specified. (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // DeletedEntityResponse result = apiInstance.DeleteTaxpayerScope(scope, code, effectiveAt, opts: opts);

                // [EARLY ACCESS] DeleteTaxpayerScope: Delete a Taxpayer Scope.
                DeletedEntityResponse result = apiInstance.DeleteTaxpayerScope(scope, code, effectiveAt);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling TaxpayerScopesApi.DeleteTaxpayerScope: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the DeleteTaxpayerScopeWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EARLY ACCESS] DeleteTaxpayerScope: Delete a Taxpayer Scope.
    ApiResponse<DeletedEntityResponse> response = apiInstance.DeleteTaxpayerScopeWithHttpInfo(scope, code, effectiveAt);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling TaxpayerScopesApi.DeleteTaxpayerScopeWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **scope** | **string** | The scope of the Taxpayer Scope to be deleted. |  |
| **code** | **string** | The code of the Taxpayer Scope to be deleted. Together with the scope this uniquely identifies the Taxpayer Scope. |  |
| **effectiveAt** | **DateTimeOrCutLabel?** | The effective datetime or cut label from which the Taxpayer Scope is deleted. Defaults to the current LUSID system datetime if not specified. | [optional]  |

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The datetime that the Taxpayer Scope was deleted. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="gettaxpayerscope"></a>
# **GetTaxpayerScope**
> TaxpayerScope GetTaxpayerScope (string scope, string code, DateTimeOrCutLabel? effectiveAt = null, DateTimeOffset? asAt = null)

[EARLY ACCESS] GetTaxpayerScope: Get a Taxpayer Scope.

Retrieve a particular Taxpayer Scope, with the options in force at an effective and asAt datetime.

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
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<TaxpayerScopesApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<TaxpayerScopesApi>();
            var scope = "scope_example";  // string | The scope of the Taxpayer Scope.
            var code = "code_example";  // string | The code of the Taxpayer Scope. Together with the scope this uniquely identifies the Taxpayer Scope.
            var effectiveAt = "effectiveAt_example";  // DateTimeOrCutLabel? | The effective datetime or cut label at which to retrieve the Taxpayer Scope. Defaults to the current LUSID system datetime if not specified. (optional) 
            var asAt = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | The asAt datetime at which to retrieve the Taxpayer Scope. Defaults to returning the latest version if not specified. (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // TaxpayerScope result = apiInstance.GetTaxpayerScope(scope, code, effectiveAt, asAt, opts: opts);

                // [EARLY ACCESS] GetTaxpayerScope: Get a Taxpayer Scope.
                TaxpayerScope result = apiInstance.GetTaxpayerScope(scope, code, effectiveAt, asAt);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling TaxpayerScopesApi.GetTaxpayerScope: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the GetTaxpayerScopeWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EARLY ACCESS] GetTaxpayerScope: Get a Taxpayer Scope.
    ApiResponse<TaxpayerScope> response = apiInstance.GetTaxpayerScopeWithHttpInfo(scope, code, effectiveAt, asAt);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling TaxpayerScopesApi.GetTaxpayerScopeWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **scope** | **string** | The scope of the Taxpayer Scope. |  |
| **code** | **string** | The code of the Taxpayer Scope. Together with the scope this uniquely identifies the Taxpayer Scope. |  |
| **effectiveAt** | **DateTimeOrCutLabel?** | The effective datetime or cut label at which to retrieve the Taxpayer Scope. Defaults to the current LUSID system datetime if not specified. | [optional]  |
| **asAt** | **DateTimeOffset?** | The asAt datetime at which to retrieve the Taxpayer Scope. Defaults to returning the latest version if not specified. | [optional]  |

### Return type

[**TaxpayerScope**](TaxpayerScope.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested Taxpayer Scope. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="listtaxpayerscopes"></a>
# **ListTaxpayerScopes**
> PagedResourceListOfTaxpayerScope ListTaxpayerScopes (DateTimeOrCutLabel? effectiveAt = null, DateTimeOffset? asAt = null, string? page = null, int? limit = null, string? filter = null, List<string>? sortBy = null)

[EARLY ACCESS] ListTaxpayerScopes: List Taxpayer Scopes.

List all the Taxpayer Scopes matching the given criteria.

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
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<TaxpayerScopesApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<TaxpayerScopesApi>();
            var effectiveAt = "effectiveAt_example";  // DateTimeOrCutLabel? | The effective datetime or cut label at which to list the Taxpayer Scopes. Defaults to the current LUSID system datetime if not specified. (optional) 
            var asAt = DateTimeOffset.Parse("2013-10-20T19:20:30+01:00");  // DateTimeOffset? | The asAt datetime at which to list Taxpayer Scopes. Defaults to returning the latest version of each Taxpayer Scope if not specified. (optional) 
            var page = "page_example";  // string? | The pagination token to use to continue listing Taxpayer Scopes; this value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt and asAt fields must not have changed since the original request. (optional) 
            var limit = 56;  // int? | When paginating, limit the results to this number. Defaults to 100 if not specified. (optional) 
            var filter = "filter_example";  // string? | Expression to filter the results. The filterable fields are Id.Scope, Id.Code, DisplayName, Description, EquivalenceGroupDatasetId.Scope, EquivalenceGroupDatasetId.Code and Version. For example, to filter on the display name, specify \"DisplayName startswith 'Example'\". For more information about filtering results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. (optional) 
            var sortBy = new List<string>?(); // List<string>? | A list of field names to sort by, each suffixed by \" ASC\" or \" DESC\". (optional) 

            try
            {
                // uncomment the below to set overrides at the request level
                // PagedResourceListOfTaxpayerScope result = apiInstance.ListTaxpayerScopes(effectiveAt, asAt, page, limit, filter, sortBy, opts: opts);

                // [EARLY ACCESS] ListTaxpayerScopes: List Taxpayer Scopes.
                PagedResourceListOfTaxpayerScope result = apiInstance.ListTaxpayerScopes(effectiveAt, asAt, page, limit, filter, sortBy);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling TaxpayerScopesApi.ListTaxpayerScopes: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the ListTaxpayerScopesWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EARLY ACCESS] ListTaxpayerScopes: List Taxpayer Scopes.
    ApiResponse<PagedResourceListOfTaxpayerScope> response = apiInstance.ListTaxpayerScopesWithHttpInfo(effectiveAt, asAt, page, limit, filter, sortBy);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling TaxpayerScopesApi.ListTaxpayerScopesWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **effectiveAt** | **DateTimeOrCutLabel?** | The effective datetime or cut label at which to list the Taxpayer Scopes. Defaults to the current LUSID system datetime if not specified. | [optional]  |
| **asAt** | **DateTimeOffset?** | The asAt datetime at which to list Taxpayer Scopes. Defaults to returning the latest version of each Taxpayer Scope if not specified. | [optional]  |
| **page** | **string?** | The pagination token to use to continue listing Taxpayer Scopes; this value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt and asAt fields must not have changed since the original request. | [optional]  |
| **limit** | **int?** | When paginating, limit the results to this number. Defaults to 100 if not specified. | [optional]  |
| **filter** | **string?** | Expression to filter the results. The filterable fields are Id.Scope, Id.Code, DisplayName, Description, EquivalenceGroupDatasetId.Scope, EquivalenceGroupDatasetId.Code and Version. For example, to filter on the display name, specify \&quot;DisplayName startswith &#39;Example&#39;\&quot;. For more information about filtering results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. | [optional]  |
| **sortBy** | [**List&lt;string&gt;?**](string.md) | A list of field names to sort by, each suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot;. | [optional]  |

### Return type

[**PagedResourceListOfTaxpayerScope**](PagedResourceListOfTaxpayerScope.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The requested Taxpayer Scopes. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

<a id="upserttaxpayerscope"></a>
# **UpsertTaxpayerScope**
> TaxpayerScope UpsertTaxpayerScope (string scope, string code, UpsertTaxpayerScopeRequest upsertTaxpayerScopeRequest)

[EARLY ACCESS] UpsertTaxpayerScope: Upsert a Taxpayer Scope.

Create a Taxpayer Scope, or replace all of its options from an effective datetime. A change becomes a new  bitemporal version: the options in force at earlier effective datetimes, and as of earlier asAt datetimes,  remain retrievable. An option that the request leaves out takes its default, and not the value it had before.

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
            // var apiInstance = ApiFactoryBuilder.Build(secretsFilename, opts: opts).Api<TaxpayerScopesApi>();

            var apiInstance = ApiFactoryBuilder.Build(secretsFilename).Api<TaxpayerScopesApi>();
            var scope = "scope_example";  // string | The scope of the Taxpayer Scope.
            var code = "code_example";  // string | The code of the Taxpayer Scope. Together with the scope this uniquely identifies the Taxpayer Scope.
            var upsertTaxpayerScopeRequest = new UpsertTaxpayerScopeRequest(); // UpsertTaxpayerScopeRequest | The options of the Taxpayer Scope from the effective datetime in the request, or the current LUSID system datetime if not specified.

            try
            {
                // uncomment the below to set overrides at the request level
                // TaxpayerScope result = apiInstance.UpsertTaxpayerScope(scope, code, upsertTaxpayerScopeRequest, opts: opts);

                // [EARLY ACCESS] UpsertTaxpayerScope: Upsert a Taxpayer Scope.
                TaxpayerScope result = apiInstance.UpsertTaxpayerScope(scope, code, upsertTaxpayerScopeRequest);
                Console.WriteLine(JsonConvert.SerializeObject(result, Formatting.Indented));
            }
            catch (ApiException e)
            {
                Console.WriteLine("Exception when calling TaxpayerScopesApi.UpsertTaxpayerScope: " + e.Message);
                Console.WriteLine("Status Code: " + e.ErrorCode);
                Console.WriteLine(e.StackTrace);
            }
        }
    }
}
```
#### Using the UpsertTaxpayerScopeWithHttpInfo variant
This returns an ApiResponse object which contains the response data, status code and headers.

```csharp
try
{
    // [EARLY ACCESS] UpsertTaxpayerScope: Upsert a Taxpayer Scope.
    ApiResponse<TaxpayerScope> response = apiInstance.UpsertTaxpayerScopeWithHttpInfo(scope, code, upsertTaxpayerScopeRequest);
    Console.WriteLine("Status Code: " + response.StatusCode);
    Console.WriteLine("Response Headers: " + JsonConvert.SerializeObject(response.Headers, Formatting.Indented));
    Console.WriteLine("Response Body: " + JsonConvert.SerializeObject(response.Data, Formatting.Indented));
}
catch (ApiException e)
{
    Console.WriteLine("Exception when calling TaxpayerScopesApi.UpsertTaxpayerScopeWithHttpInfo: " + e.Message);
    Console.WriteLine("Status Code: " + e.ErrorCode);
    Console.WriteLine(e.StackTrace);
}
```

### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **scope** | **string** | The scope of the Taxpayer Scope. |  |
| **code** | **string** | The code of the Taxpayer Scope. Together with the scope this uniquely identifies the Taxpayer Scope. |  |
| **upsertTaxpayerScopeRequest** | [**UpsertTaxpayerScopeRequest**](UpsertTaxpayerScopeRequest.md) | The options of the Taxpayer Scope from the effective datetime in the request, or the current LUSID system datetime if not specified. |  |

### Return type

[**TaxpayerScope**](TaxpayerScope.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The Taxpayer Scope as it stands from the effective datetime. |  -  |
| **400** | The details of the input related failure |  -  |
| **0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)


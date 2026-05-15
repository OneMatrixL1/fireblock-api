# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetAllApiKeys**](ApiKeysApi.md#GetAllApiKeys) | **Get** /cosigners/{cosignerId}/api_keys | Get all API keys
[**GetApiKey**](ApiKeysApi.md#GetApiKey) | **Get** /cosigners/{cosignerId}/api_keys/{apiKeyId} | Get API key
[**GetRequestStatus**](ApiKeysApi.md#GetRequestStatus) | **Get** /cosigners/{cosignerId}/api_keys/{apiKeyId}/{requestId} | Get request status
[**PairApiKey**](ApiKeysApi.md#PairApiKey) | **Put** /cosigners/{cosignerId}/api_keys/{apiKeyId} | Pair API key
[**UnpairApiKey**](ApiKeysApi.md#UnpairApiKey) | **Delete** /cosigners/{cosignerId}/api_keys/{apiKeyId} | Unpair API key
[**UpdateApiKeyCallbackHandler**](ApiKeysApi.md#UpdateApiKeyCallbackHandler) | **Patch** /cosigners/{cosignerId}/api_keys/{apiKeyId} | Update API key callback handler

# **GetAllApiKeys**
> InlineResponse200178 GetAllApiKeys(ctx, cosignerId, optional)
Get all API keys

Get all cosigner paired API keys (paginated). **Note:** These endpoints are currently in beta and might be subject to changes. </br>Endpoint Permission: Admin and Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **cosignerId** | **string**| (Required) The unique identifier of the cosigner | 
 **optional** | ***ApiKeysApiGetAllApiKeysOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ApiKeysApiGetAllApiKeysOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **order** | **optional.String**| ASC / DESC ordering (default DESC) | 
 **pageCursor** | **optional.String**| Cursor of the required page | 
 **pageSize** | **optional.String**| Maximum number of items in the page | 

### Return type

[**InlineResponse200178**](inline_response_200_178.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetApiKey**
> InlineResponse200177 GetApiKey(ctx, cosignerId, apiKeyId)
Get API key

Get an API key by ID. **Note:** These endpoints are currently in beta and might be subject to changes. </br>Endpoint Permission: Admin and Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **cosignerId** | **string**| (Required) The unique identifier of the cosigner | 
  **apiKeyId** | **string**| (Required) The unique identifier of the API key | 

### Return type

[**InlineResponse200177**](inline_response_200_177.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetRequestStatus**
> InlineResponse200176 GetRequestStatus(ctx, cosignerId, apiKeyId, requestId)
Get request status

Get the status of an asynchronous request </br>Endpoint Permission: Admin and Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **cosignerId** | **string**| (Required) The unique identifier of the cosigner | 
  **apiKeyId** | **string**| (Required) The unique identifier of the API key | 
  **requestId** | **string**| (Required)  | 

### Return type

[**InlineResponse200176**](inline_response_200_176.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **PairApiKey**
> InlineResponse2023 PairApiKey(ctx, cosignerId, apiKeyId, optional)
Pair API key

Pair an API key to a cosigner </br>Endpoint Permission: Admin and Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **cosignerId** | **string**| (Required) The unique identifier of the cosigner | 
  **apiKeyId** | **string**| (Required) The unique identifier of the API key | 
 **optional** | ***ApiKeysApiPairApiKeyOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ApiKeysApiPairApiKeyOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **body** | [**optional.Interface of ApiKeysApiKeyIdBody**](ApiKeysApiKeyIdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2023**](inline_response_202_3.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **UnpairApiKey**
> InlineResponse200177 UnpairApiKey(ctx, cosignerId, apiKeyId)
Unpair API key

Unpair an API key from a cosigner </br>Endpoint Permission: Admin and Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **cosignerId** | **string**| (Required) The unique identifier of the cosigner | 
  **apiKeyId** | **string**| (Required) The unique identifier of the API key | 

### Return type

[**InlineResponse200177**](inline_response_200_177.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **UpdateApiKeyCallbackHandler**
> InlineResponse2023 UpdateApiKeyCallbackHandler(ctx, cosignerId, apiKeyId, optional)
Update API key callback handler

Update the callback handler of an API key </br>Endpoint Permission: Admin and Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **cosignerId** | **string**| (Required) The unique identifier of the cosigner | 
  **apiKeyId** | **string**| (Required) The unique identifier of the API key | 
 **optional** | ***ApiKeysApiUpdateApiKeyCallbackHandlerOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ApiKeysApiUpdateApiKeyCallbackHandlerOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **body** | [**optional.Interface of ApiKeysApiKeyIdBody1**](ApiKeysApiKeyIdBody1.md)|  | 

### Return type

[**InlineResponse2023**](inline_response_202_3.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


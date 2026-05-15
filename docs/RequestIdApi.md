# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetRequestStatus**](RequestIdApi.md#GetRequestStatus) | **Get** /cosigners/{cosignerId}/api_keys/{apiKeyId}/{requestId} | Get request status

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


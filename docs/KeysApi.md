# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetListOfMpcKeys**](KeysApi.md#GetListOfMpcKeys) | **Get** /keys/mpc/list | Get list of mpc keys
[**GetListOfMpcKeysByUserid**](KeysApi.md#GetListOfMpcKeysByUserid) | **Get** /keys/mpc/list/{userId} | Get list of mpc keys by &#x60;userId&#x60;

# **GetListOfMpcKeys**
> InlineResponse20054 GetListOfMpcKeys(ctx, )
Get list of mpc keys

Returns a list of MPC signing keys of the workspace. For each key, the list of players associated with it is attached. **Note:**  This endpoint is currently in beta and might be subject to changes.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**InlineResponse20054**](inline_response_200_54.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetListOfMpcKeysByUserid**
> InlineResponse20054 GetListOfMpcKeysByUserid(ctx, userId)
Get list of mpc keys by `userId`

Returns a list of MPC signing keys of a specific user. For each key, the list of players associated with it is attached. **Note:** This endpoint is currently in beta and might be subject to changes.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **userId** | **string**| (Required) The id for the user | 

### Return type

[**InlineResponse20054**](inline_response_200_54.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


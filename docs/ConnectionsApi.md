# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateANewWeb3Connection**](ConnectionsApi.md#CreateANewWeb3Connection) | **Post** /connections/wc | Create a new Web3 connection.
[**ListAllOpenWeb3Connections**](ConnectionsApi.md#ListAllOpenWeb3Connections) | **Get** /connections | List all open Web3 connections.
[**RemoveAnExistingWeb3Connection**](ConnectionsApi.md#RemoveAnExistingWeb3Connection) | **Delete** /connections/wc/{id} | Remove an existing Web3 connection.
[**RespondToAPendingWeb3ConnectionRequest**](ConnectionsApi.md#RespondToAPendingWeb3ConnectionRequest) | **Put** /connections/wc/{id} | Respond to a pending Web3 connection request.

# **CreateANewWeb3Connection**
> InlineResponse20111 CreateANewWeb3Connection(ctx, optional)
Create a new Web3 connection.

Initiate a new Web3 connection.  * Note: After this succeeds, make a request to `PUT /v1/connections/wc/{id}` (below) to approve or reject the new Web3 connection.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***ConnectionsApiCreateANewWeb3ConnectionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ConnectionsApiCreateANewWeb3ConnectionOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of ConnectionsWcBody**](ConnectionsWcBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 
 **xEndUserWalletId** | **optional.**| Unique ID of the End-User wallet to the API request. Required for end-user wallet operations. | 

### Return type

[**InlineResponse20111**](inline_response_201_11.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ListAllOpenWeb3Connections**
> InlineResponse200139 ListAllOpenWeb3Connections(ctx, optional)
List all open Web3 connections.

Get open Web3 connections.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***ConnectionsApiListAllOpenWeb3ConnectionsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ConnectionsApiListAllOpenWeb3ConnectionsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order** | **optional.String**| List order; ascending or descending. | 
 **id** | **optional.String**| Parsed filter object | 
 **userId** | **optional.String**| Parsed filter object | 
 **vaultAccountId** | **optional.String**| Parsed filter object | 
 **connectionMethod** | **optional.String**| Parsed filter object | 
 **feeLevel** | **optional.String**| Parsed filter object | 
 **appUrl** | **optional.String**| Parsed filter object | 
 **appName** | **optional.String**| Parsed filter object | 
 **sort** | **optional.String**| Property to sort Web3 connections by. | 
 **pageSize** | **optional.String**| Amount of results to return in the next page. | 
 **next** | **optional.String**| Cursor to the next page | 
 **xEndUserWalletId** | **optional.String**| Unique ID of the End-User wallet to the API request. Required for end-user wallet operations. | 

### Return type

[**InlineResponse200139**](inline_response_200_139.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **RemoveAnExistingWeb3Connection**
> RemoveAnExistingWeb3Connection(ctx, id, optional)
Remove an existing Web3 connection.

Remove a Web3 connection

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **id** | **string**| (Required) The ID of the existing Web3 connection to remove. | 
 **optional** | ***ConnectionsApiRemoveAnExistingWeb3ConnectionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ConnectionsApiRemoveAnExistingWeb3ConnectionOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xEndUserWalletId** | **optional.String**| Unique ID of the End-User wallet to the API request. Required for end-user wallet operations. | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **RespondToAPendingWeb3ConnectionRequest**
> RespondToAPendingWeb3ConnectionRequest(ctx, id, optional)
Respond to a pending Web3 connection request.

Submit a response to *approve* or *reject* an initiated Web3 connection. * Note: This call is used to complete your `POST /v1/connections/wc/` request.  After this succeeds, your new Web3 connection is created and functioning.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **id** | **string**| (Required) The ID of the existing Web3 connection to remove. | 
 **optional** | ***ConnectionsApiRespondToAPendingWeb3ConnectionRequestOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ConnectionsApiRespondToAPendingWeb3ConnectionRequestOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of WcIdBody**](WcIdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 
 **xEndUserWalletId** | **optional.**| Unique ID of the End-User wallet to the API request. Required for end-user wallet operations. | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


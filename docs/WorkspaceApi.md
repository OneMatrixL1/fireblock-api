# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**Freeze**](WorkspaceApi.md#Freeze) | **Post** /workspace/freeze | Freeze
[**GetWorkspace**](WorkspaceApi.md#GetWorkspace) | **Get** /workspace | Get workspace

# **Freeze**
> Freeze(ctx, optional)
Freeze

Freezes a Workspace so that ALL operations by ANY user are blocked. You should only perform this action when the workspace faces imminent risk, such as when you have a security breach. To unfreeze a workspace, the workspace Owner must submit a request to Fireblocks Support. **NOTE:**  - This operation can only be performed by the workspace Admins - Your workspace continues to receive incoming transfers during this time. </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***WorkspaceApiFreezeOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WorkspaceApiFreezeOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetWorkspace**
> InlineResponse2011 GetWorkspace(ctx, )
Get workspace

Returns the workspace ID and name for the authenticated user. 

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**InlineResponse2011**](inline_response_201_1.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


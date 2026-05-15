# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CancelAnApprovalRequestById**](ApprovalRequestsApi.md#CancelAnApprovalRequestById) | **Post** /tags/approval_requests/{id}/cancel | Cancel an approval request by id
[**GetAnApprovalRequestById**](ApprovalRequestsApi.md#GetAnApprovalRequestById) | **Get** /tags/approval_requests/{id} | Get an approval request by id

# **CancelAnApprovalRequestById**
> CancelAnApprovalRequestById(ctx, id, optional)
Cancel an approval request by id

Cancel an approval request by id. Can only cancel requests in PENDING status. Returns 202 Accepted when the cancellation is processed.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **id** | **string**| (Required)  | 
 **optional** | ***ApprovalRequestsApiCancelAnApprovalRequestByIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ApprovalRequestsApiCancelAnApprovalRequestByIdOpts struct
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

# **GetAnApprovalRequestById**
> InlineResponse200174 GetAnApprovalRequestById(ctx, id)
Get an approval request by id

Get an approval request by id

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **id** | **string**| (Required)  | 

### Return type

[**InlineResponse200174**](inline_response_200_174.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


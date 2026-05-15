# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetResendJobStatus**](ResendFailedApi.md#GetResendJobStatus) | **Get** /webhooks/{webhookId}/notifications/resend_failed/jobs/{jobId} | Get resend job status
[**ResendFailedNotifications**](ResendFailedApi.md#ResendFailedNotifications) | **Post** /webhooks/{webhookId}/notifications/resend_failed | Resend failed notifications

# **GetResendJobStatus**
> InlineResponse20089 GetResendJobStatus(ctx, webhookId, jobId)
Get resend job status

Get the status of a resend job 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **webhookId** | **string**| (Required) The ID of the webhook | 
  **jobId** | **string**| (Required) The ID of the resend job | 

### Return type

[**InlineResponse20089**](inline_response_200_89.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ResendFailedNotifications**
> InlineResponse20090 ResendFailedNotifications(ctx, webhookId, optional)
Resend failed notifications

Resend all failed notifications for a webhook in the last 24 hours  Endpoint Permission: Owner, Admin, Non-Signing Admin, Editor, Signer. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **webhookId** | **string**| (Required) The ID of the webhook | 
 **optional** | ***ResendFailedApiResendFailedNotificationsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ResendFailedApiResendFailedNotificationsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of NotificationsResendFailedBody**](NotificationsResendFailedBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20090**](inline_response_200_90.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


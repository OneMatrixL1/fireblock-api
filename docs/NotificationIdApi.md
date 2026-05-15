# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetNotificationAttempts**](NotificationIdApi.md#GetNotificationAttempts) | **Get** /webhooks/{webhookId}/notifications/{notificationId}/attempts | Get notification attempts
[**GetNotificationById**](NotificationIdApi.md#GetNotificationById) | **Get** /webhooks/{webhookId}/notifications/{notificationId} | Get notification by id
[**ResendNotificationById**](NotificationIdApi.md#ResendNotificationById) | **Post** /webhooks/{webhookId}/notifications/{notificationId}/resend | Resend notification by id

# **GetNotificationAttempts**
> InlineResponse20087 GetNotificationAttempts(ctx, webhookId, notificationId, optional)
Get notification attempts

Get notification attempts by notification id 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **webhookId** | **string**| (Required) The ID of the webhook to fetch | 
  **notificationId** | **string**| (Required) The ID of the notification to fetch | 
 **optional** | ***NotificationIdApiGetNotificationAttemptsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NotificationIdApiGetNotificationAttemptsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **pageCursor** | **optional.String**| Cursor of the required page | 
 **pageSize** | **optional.String**| Maximum number of items in the page | 

### Return type

[**InlineResponse20087**](inline_response_200_87.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetNotificationById**
> InlineResponse20088 GetNotificationById(ctx, webhookId, notificationId, optional)
Get notification by id

Get notification by id 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **webhookId** | **string**| (Required) The ID of the webhook to fetch | 
  **notificationId** | **string**| (Required) The ID of the notification to fetch | 
 **optional** | ***NotificationIdApiGetNotificationByIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NotificationIdApiGetNotificationByIdOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **includeData** | **optional.String**| Include the data of the notification | 

### Return type

[**InlineResponse20088**](inline_response_200_88.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ResendNotificationById**
> ResendNotificationById(ctx, webhookId, notificationId, optional)
Resend notification by id

Resend notification by ID  Endpoint Permission: Owner, Admin, Non-Signing Admin, Editor, Signer. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **webhookId** | **string**| (Required) The ID of the webhook | 
  **notificationId** | **string**| (Required) The ID of the notification | 
 **optional** | ***NotificationIdApiResendNotificationByIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NotificationIdApiResendNotificationByIdOpts struct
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


# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetAllNotificationsByWebhookId**](NotificationsApi.md#GetAllNotificationsByWebhookId) | **Get** /webhooks/{webhookId}/notifications | Get all notifications by webhook id
[**GetNotificationAttempts**](NotificationsApi.md#GetNotificationAttempts) | **Get** /webhooks/{webhookId}/notifications/{notificationId}/attempts | Get notification attempts
[**GetNotificationById**](NotificationsApi.md#GetNotificationById) | **Get** /webhooks/{webhookId}/notifications/{notificationId} | Get notification by id
[**GetResendJobStatus**](NotificationsApi.md#GetResendJobStatus) | **Get** /webhooks/{webhookId}/notifications/resend_failed/jobs/{jobId} | Get resend job status
[**ResendFailedNotifications**](NotificationsApi.md#ResendFailedNotifications) | **Post** /webhooks/{webhookId}/notifications/resend_failed | Resend failed notifications
[**ResendNotificationById**](NotificationsApi.md#ResendNotificationById) | **Post** /webhooks/{webhookId}/notifications/{notificationId}/resend | Resend notification by id
[**ResendNotificationsByResourceId**](NotificationsApi.md#ResendNotificationsByResourceId) | **Post** /webhooks/{webhookId}/notifications/resend_by_resource | Resend notifications by resource Id

# **GetAllNotificationsByWebhookId**
> InlineResponse20091 GetAllNotificationsByWebhookId(ctx, webhookId, optional)
Get all notifications by webhook id

Get all notifications by webhook id (paginated) 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **webhookId** | **string**| (Required)  | 
 **optional** | ***NotificationsApiGetAllNotificationsByWebhookIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NotificationsApiGetAllNotificationsByWebhookIdOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **order** | **optional.String**| ASC / DESC ordering (default DESC) | 
 **sortBy** | **optional.String**| Sort by field | 
 **pageCursor** | **optional.String**| Cursor of the required page | 
 **pageSize** | **optional.String**| Maximum number of items in the page | 
 **startTime** | **optional.String**| Start time in milliseconds since epoch to filter by notifications created after this time (default 31 days ago) | 
 **endTime** | **optional.String**| End time in milliseconds since epoch to filter by notifications created before this time (default current time) | 
 **statuses** | **optional.String**| List of notification statuses to filter by | 
 **events** | **optional.String**| List of webhook event types to filter by | 
 **resourceId** | **optional.String**| Resource ID to filter by | 

### Return type

[**InlineResponse20091**](inline_response_200_91.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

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
 **optional** | ***NotificationsApiGetNotificationAttemptsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NotificationsApiGetNotificationAttemptsOpts struct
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
 **optional** | ***NotificationsApiGetNotificationByIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NotificationsApiGetNotificationByIdOpts struct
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
 **optional** | ***NotificationsApiResendFailedNotificationsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NotificationsApiResendFailedNotificationsOpts struct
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
 **optional** | ***NotificationsApiResendNotificationByIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NotificationsApiResendNotificationByIdOpts struct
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

# **ResendNotificationsByResourceId**
> ResendNotificationsByResourceId(ctx, webhookId, optional)
Resend notifications by resource Id

Resend notifications by resource Id  Endpoint Permission: Owner, Admin, Non-Signing Admin, Editor, Signer. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **webhookId** | **string**| (Required) The ID of the webhook | 
 **optional** | ***NotificationsApiResendNotificationsByResourceIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NotificationsApiResendNotificationsByResourceIdOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of NotificationsResendByResourceBody**](NotificationsResendByResourceBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


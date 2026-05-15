# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateANewWebhook**](WebhooksApi.md#CreateANewWebhook) | **Post** /webhooks | Create a new webhook
[**DeleteWebhook**](WebhooksApi.md#DeleteWebhook) | **Delete** /webhooks/{webhookId} | Delete webhook
[**GetAllNotificationsByWebhookId**](WebhooksApi.md#GetAllNotificationsByWebhookId) | **Get** /webhooks/{webhookId}/notifications | Get all notifications by webhook id
[**GetAllWebhooks**](WebhooksApi.md#GetAllWebhooks) | **Get** /webhooks | Get all webhooks
[**GetNotificationAttempts**](WebhooksApi.md#GetNotificationAttempts) | **Get** /webhooks/{webhookId}/notifications/{notificationId}/attempts | Get notification attempts
[**GetNotificationById**](WebhooksApi.md#GetNotificationById) | **Get** /webhooks/{webhookId}/notifications/{notificationId} | Get notification by id
[**GetResendJobStatus**](WebhooksApi.md#GetResendJobStatus) | **Get** /webhooks/{webhookId}/notifications/resend_failed/jobs/{jobId} | Get resend job status
[**GetWebhookById**](WebhooksApi.md#GetWebhookById) | **Get** /webhooks/{webhookId} | Get webhook by id
[**GetWebhookMetrics**](WebhooksApi.md#GetWebhookMetrics) | **Get** /webhooks/{webhookId}/metrics/{metricName} | Get webhook metrics
[**ResendFailedNotifications**](WebhooksApi.md#ResendFailedNotifications) | **Post** /webhooks/{webhookId}/notifications/resend_failed | Resend failed notifications
[**ResendFailedWebhooks**](WebhooksApi.md#ResendFailedWebhooks) | **Post** /webhooks/resend | Resend failed webhooks
[**ResendNotificationById**](WebhooksApi.md#ResendNotificationById) | **Post** /webhooks/{webhookId}/notifications/{notificationId}/resend | Resend notification by id
[**ResendNotificationsByResourceId**](WebhooksApi.md#ResendNotificationsByResourceId) | **Post** /webhooks/{webhookId}/notifications/resend_by_resource | Resend notifications by resource Id
[**ResendWebhooksForATransactionById**](WebhooksApi.md#ResendWebhooksForATransactionById) | **Post** /webhooks/resend/{txId} | Resend webhooks for a transaction by ID
[**UpdateWebhook**](WebhooksApi.md#UpdateWebhook) | **Patch** /webhooks/{webhookId} | Update webhook

# **CreateANewWebhook**
> InlineResponse20092 CreateANewWebhook(ctx, optional)
Create a new webhook

Creates a new webhook, which will be triggered on the specified events  **Endpoint Permissions:** Owner, Admin, Non-Signing Admin. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***WebhooksApiCreateANewWebhookOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WebhooksApiCreateANewWebhookOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of WebhooksBody**](WebhooksBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20092**](inline_response_200_92.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **DeleteWebhook**
> InlineResponse20092 DeleteWebhook(ctx, webhookId)
Delete webhook

Delete a webhook by its id  Endpoint Permission: Owner, Admin, Non-Signing Admin. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **webhookId** | **string**| (Required) The unique identifier of the webhook | 

### Return type

[**InlineResponse20092**](inline_response_200_92.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetAllNotificationsByWebhookId**
> InlineResponse20091 GetAllNotificationsByWebhookId(ctx, webhookId, optional)
Get all notifications by webhook id

Get all notifications by webhook id (paginated) 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **webhookId** | **string**| (Required)  | 
 **optional** | ***WebhooksApiGetAllNotificationsByWebhookIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WebhooksApiGetAllNotificationsByWebhookIdOpts struct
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

# **GetAllWebhooks**
> InlineResponse20093 GetAllWebhooks(ctx, optional)
Get all webhooks

Get all webhooks (paginated). 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***WebhooksApiGetAllWebhooksOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WebhooksApiGetAllWebhooksOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order** | **optional.String**| ASC / DESC ordering (default DESC) | 
 **pageCursor** | **optional.String**| Cursor of the required page | 
 **pageSize** | **optional.String**| Maximum number of items in the page | 

### Return type

[**InlineResponse20093**](inline_response_200_93.md)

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
 **optional** | ***WebhooksApiGetNotificationAttemptsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WebhooksApiGetNotificationAttemptsOpts struct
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
 **optional** | ***WebhooksApiGetNotificationByIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WebhooksApiGetNotificationByIdOpts struct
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

# **GetWebhookById**
> InlineResponse20092 GetWebhookById(ctx, webhookId)
Get webhook by id

Retrieve a webhook by its id 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **webhookId** | **string**| (Required) The unique identifier of the webhook | 

### Return type

[**InlineResponse20092**](inline_response_200_92.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetWebhookMetrics**
> InlineResponse20086 GetWebhookMetrics(ctx, webhookId, metricName)
Get webhook metrics

Get webhook metrics by webhook id and metric name 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **webhookId** | **string**| (Required)  | 
  **metricName** | **string**| (Required) Name of the metric to retrieve | 

### Return type

[**InlineResponse20086**](inline_response_200_86.md)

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
 **optional** | ***WebhooksApiResendFailedNotificationsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WebhooksApiResendFailedNotificationsOpts struct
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

# **ResendFailedWebhooks**
> InlineResponse20085 ResendFailedWebhooks(ctx, optional)
Resend failed webhooks

Resends all failed webhook notifications.  Learn more about Fireblocks Webhooks in the following [guide](https://developers.fireblocks.com/docs/configure-webhooks).  </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***WebhooksApiResendFailedWebhooksOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WebhooksApiResendFailedWebhooksOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20085**](inline_response_200_85.md)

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
 **optional** | ***WebhooksApiResendNotificationByIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WebhooksApiResendNotificationByIdOpts struct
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
 **optional** | ***WebhooksApiResendNotificationsByResourceIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WebhooksApiResendNotificationsByResourceIdOpts struct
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

# **ResendWebhooksForATransactionById**
> InlineResponse201 ResendWebhooksForATransactionById(ctx, txId, optional)
Resend webhooks for a transaction by ID

Resends webhook notifications for a transaction by its unique identifier.  Learn more about Fireblocks Webhooks in the following [guide](https://developers.fireblocks.com/docs/configure-webhooks).  **Endpoint Permissions:** Admin, Non-Signing Admin, Signer, Approver, Editor. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **txId** | **string**| (Required) The ID of the transaction for webhooks | 
 **optional** | ***WebhooksApiResendWebhooksForATransactionByIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WebhooksApiResendWebhooksForATransactionByIdOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of ResendTxIdBody**](ResendTxIdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse201**](inline_response_201.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **UpdateWebhook**
> InlineResponse20092 UpdateWebhook(ctx, webhookId, optional)
Update webhook

Update a webhook by its id  Endpoint Permission: Owner, Admin, Non-Signing Admin. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **webhookId** | **string**| (Required) The unique identifier of the webhook | 
 **optional** | ***WebhooksApiUpdateWebhookOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WebhooksApiUpdateWebhookOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of WebhooksWebhookIdBody**](WebhooksWebhookIdBody.md)|  | 

### Return type

[**InlineResponse20092**](inline_response_200_92.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


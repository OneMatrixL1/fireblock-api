# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetNotificationAttempts**](AttemptsApi.md#GetNotificationAttempts) | **Get** /webhooks/{webhookId}/notifications/{notificationId}/attempts | Get notification attempts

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
 **optional** | ***AttemptsApiGetNotificationAttemptsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AttemptsApiGetNotificationAttemptsOpts struct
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


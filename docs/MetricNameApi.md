# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetWebhookMetrics**](MetricNameApi.md#GetWebhookMetrics) | **Get** /webhooks/{webhookId}/metrics/{metricName} | Get webhook metrics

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


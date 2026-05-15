# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetCustomerIntegrationById**](IntegrationsApi.md#GetCustomerIntegrationById) | **Get** /screening/trlink/customers/{customerId}/integrations/{customerIntegrationId} | Get customer integration by ID
[**GetCustomerIntegrations**](IntegrationsApi.md#GetCustomerIntegrations) | **Get** /screening/trlink/customers/{customerId}/integrations | Get customer integrations

# **GetCustomerIntegrationById**
> InlineResponse200152 GetCustomerIntegrationById(ctx, customerId, customerIntegrationId)
Get customer integration by ID

Retrieves detailed information about a specific customer integration.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerId** | **string**| (Required) Customer unique identifier | 
  **customerIntegrationId** | **string**| (Required) Customer integration unique identifier | 

### Return type

[**InlineResponse200152**](inline_response_200_152.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetCustomerIntegrations**
> []InlineResponse200153 GetCustomerIntegrations(ctx, customerId)
Get customer integrations

Retrieves all TRSupport integrations for a specific customer. Returns a list of partner integrations configured for Travel Rule compliance.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerId** | **string**| (Required) Customer unique identifier | 

### Return type

[**[]InlineResponse200153**](inline_response_200_153.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


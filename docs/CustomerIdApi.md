# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DeleteCustomer**](CustomerIdApi.md#DeleteCustomer) | **Delete** /screening/trlink/customers/{customerId} | Delete customer
[**GetCustomerById**](CustomerIdApi.md#GetCustomerById) | **Get** /screening/trlink/customers/{customerId} | Get customer by ID
[**GetCustomerIntegrationById**](CustomerIdApi.md#GetCustomerIntegrationById) | **Get** /screening/trlink/customers/{customerId}/integrations/{customerIntegrationId} | Get customer integration by ID
[**GetCustomerIntegrations**](CustomerIdApi.md#GetCustomerIntegrations) | **Get** /screening/trlink/customers/{customerId}/integrations | Get customer integrations
[**UpdateCustomer**](CustomerIdApi.md#UpdateCustomer) | **Put** /screening/trlink/customers/{customerId} | Update customer

# **DeleteCustomer**
> DeleteCustomer(ctx, customerId)
Delete customer

Deletes a customer and all associated integrations. This action cannot be undone.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerId** | **string**| (Required) Customer unique identifier | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetCustomerById**
> InlineResponse200154 GetCustomerById(ctx, customerId)
Get customer by ID

Retrieves detailed information about a specific customer by their unique identifier.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerId** | **string**| (Required) Customer unique identifier | 

### Return type

[**InlineResponse200154**](inline_response_200_154.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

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

# **UpdateCustomer**
> InlineResponse200154 UpdateCustomer(ctx, customerId, optional)
Update customer

Updates an existing customer's information. All fields are optional - only provided fields will be updated.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerId** | **string**| (Required) Customer unique identifier | 
 **optional** | ***CustomerIdApiUpdateCustomerOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a CustomerIdApiUpdateCustomerOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of CustomersCustomerIdBody**](CustomersCustomerIdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200154**](inline_response_200_154.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


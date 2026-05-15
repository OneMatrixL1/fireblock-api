# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DeleteWorkflowConfiguration**](ConfigIdApi.md#DeleteWorkflowConfiguration) | **Delete** /payments/workflow_config/{configId} | Delete workflow configuration
[**RetrieveWorkflowConfiguration**](ConfigIdApi.md#RetrieveWorkflowConfiguration) | **Get** /payments/workflow_config/{configId} | Retrieve workflow configuration

# **DeleteWorkflowConfiguration**
> InlineResponse20074 DeleteWorkflowConfiguration(ctx, configId)
Delete workflow configuration

Delete a configuration using the specified \"configId\".

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **configId** | **string**| (Required)  | 

### Return type

[**InlineResponse20074**](inline_response_200_74.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **RetrieveWorkflowConfiguration**
> InlineResponse20073 RetrieveWorkflowConfiguration(ctx, configId)
Retrieve workflow configuration

Retrieve a previously created workflow configuration using the specified \"configId\".

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **configId** | **string**| (Required)  | 

### Return type

[**InlineResponse20073**](inline_response_200_73.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


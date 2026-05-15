# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreatePaymentFlowConfiguration**](WorkflowConfigApi.md#CreatePaymentFlowConfiguration) | **Post** /payments/workflow_config | Create payment flow configuration
[**DeleteWorkflowConfiguration**](WorkflowConfigApi.md#DeleteWorkflowConfiguration) | **Delete** /payments/workflow_config/{configId} | Delete workflow configuration
[**RetrieveWorkflowConfiguration**](WorkflowConfigApi.md#RetrieveWorkflowConfiguration) | **Get** /payments/workflow_config/{configId} | Retrieve workflow configuration

# **CreatePaymentFlowConfiguration**
> InlineResponse20073 CreatePaymentFlowConfiguration(ctx, optional)
Create payment flow configuration

Generate a new configuration ID to be used for initiating executions in subsequent phases. This configuration should include the operations you intend to incorporate into the workflow, such as TRANSFER, CONVERT, and DISBURSE, in addition to your pre-screening preferences, which are disabled by default.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***WorkflowConfigApiCreatePaymentFlowConfigurationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WorkflowConfigApiCreatePaymentFlowConfigurationOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of PaymentsWorkflowConfigBody**](PaymentsWorkflowConfigBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20073**](inline_response_200_73.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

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


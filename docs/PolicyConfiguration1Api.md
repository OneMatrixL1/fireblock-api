# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetAmlScreeningPolicyConfiguration**](PolicyConfiguration1Api.md#GetAmlScreeningPolicyConfiguration) | **Get** /screening/aml/policy_configuration | Get AML Screening Policy Configuration
[**UpdateAmlConfiguration**](PolicyConfiguration1Api.md#UpdateAmlConfiguration) | **Put** /screening/aml/policy_configuration | Update AML Configuration

# **GetAmlScreeningPolicyConfiguration**
> InlineResponse200147 GetAmlScreeningPolicyConfiguration(ctx, )
Get AML Screening Policy Configuration

Retrieves the configuration for Travel Rule screening policy.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**InlineResponse200147**](inline_response_200_147.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **UpdateAmlConfiguration**
> InlineResponse200147 UpdateAmlConfiguration(ctx, optional)
Update AML Configuration

Updates bypass screening, inbound delay, or outbound delay configurations for AML.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***PolicyConfiguration1ApiUpdateAmlConfigurationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a PolicyConfiguration1ApiUpdateAmlConfigurationOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200147**](inline_response_200_147.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


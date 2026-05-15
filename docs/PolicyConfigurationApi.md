# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetTravelRuleScreeningPolicyConfiguration**](PolicyConfigurationApi.md#GetTravelRuleScreeningPolicyConfiguration) | **Get** /screening/travel_rule/policy_configuration | Get Travel Rule Screening Policy Configuration
[**UpdateTravelRuleConfiguration**](PolicyConfigurationApi.md#UpdateTravelRuleConfiguration) | **Put** /screening/travel_rule/policy_configuration | Update Travel Rule Configuration

# **GetTravelRuleScreeningPolicyConfiguration**
> InlineResponse200147 GetTravelRuleScreeningPolicyConfiguration(ctx, )
Get Travel Rule Screening Policy Configuration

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

# **UpdateTravelRuleConfiguration**
> InlineResponse200147 UpdateTravelRuleConfiguration(ctx, optional)
Update Travel Rule Configuration

Updates bypass screening, inbound delay, or outbound delay configurations for Travel Rule.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***PolicyConfigurationApiUpdateTravelRuleConfigurationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a PolicyConfigurationApiUpdateTravelRuleConfigurationOpts struct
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


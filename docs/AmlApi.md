# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AmlViewPostScreeningPolicy**](AmlApi.md#AmlViewPostScreeningPolicy) | **Get** /screening/aml/post_screening_policy | AML - View Post-Screening Policy
[**AmlViewScreeningPolicy**](AmlApi.md#AmlViewScreeningPolicy) | **Get** /screening/aml/screening_policy | AML - View Screening Policy
[**GetAmlScreeningPolicyConfiguration**](AmlApi.md#GetAmlScreeningPolicyConfiguration) | **Get** /screening/aml/policy_configuration | Get AML Screening Policy Configuration
[**SetAmlVerdictForManualScreeningVerdict**](AmlApi.md#SetAmlVerdictForManualScreeningVerdict) | **Post** /screening/aml/verdict/manual | Set AML Verdict for Manual Screening Verdict.
[**UpdateAmlConfiguration**](AmlApi.md#UpdateAmlConfiguration) | **Put** /screening/aml/policy_configuration | Update AML Configuration

# **AmlViewPostScreeningPolicy**
> InlineResponse200145 AmlViewPostScreeningPolicy(ctx, )
AML - View Post-Screening Policy

Get the post-screening policy for AML.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**InlineResponse200145**](inline_response_200_145.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **AmlViewScreeningPolicy**
> InlineResponse200146 AmlViewScreeningPolicy(ctx, )
AML - View Screening Policy

Get the screening policy for AML.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**InlineResponse200146**](inline_response_200_146.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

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

# **SetAmlVerdictForManualScreeningVerdict**
> InlineResponse200149 SetAmlVerdictForManualScreeningVerdict(ctx, optional)
Set AML Verdict for Manual Screening Verdict.

Set AML verdict for incoming transactions when Manual Screening Verdict feature is enabled.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***AmlApiSetAmlVerdictForManualScreeningVerdictOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AmlApiSetAmlVerdictForManualScreeningVerdictOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of VerdictManualBody**](VerdictManualBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200149**](inline_response_200_149.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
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
 **optional** | ***AmlApiUpdateAmlConfigurationOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AmlApiUpdateAmlConfigurationOpts struct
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


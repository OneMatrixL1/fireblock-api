# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ApproveProviderTermsOfService**](ApproveTermsOfServiceApi.md#ApproveProviderTermsOfService) | **Post** /staking/providers/{providerId}/approveTermsOfService | Approve provider terms of service

# **ApproveProviderTermsOfService**
> ApproveProviderTermsOfService(ctx, providerId, optional)
Approve provider terms of service

Approves the provider's terms of service. Must be called once before performing any staking operation with this provider.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **providerId** | **string**| (Required) Unique identifier of the staking provider. | 
 **optional** | ***ApproveTermsOfServiceApiApproveProviderTermsOfServiceOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ApproveTermsOfServiceApiApproveProviderTermsOfServiceOpts struct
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


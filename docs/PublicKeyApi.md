# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetPublicKeyForPiiEncryption**](PublicKeyApi.md#GetPublicKeyForPiiEncryption) | **Get** /screening/trlink/customers/integration/{customerIntegrationId}/public_key | Get public key for PII encryption

# **GetPublicKeyForPiiEncryption**
> InlineResponse200155 GetPublicKeyForPiiEncryption(ctx, customerIntegrationId)
Get public key for PII encryption

Retrieves the partner's public key in JWK format for encrypting PII data in Travel Rule Messages. Use this key to encrypt sensitive originator and beneficiary information before sending Travel Rule messages.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerIntegrationId** | **string**| (Required) Customer integration unique identifier | 

### Return type

[**InlineResponse200155**](inline_response_200_155.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


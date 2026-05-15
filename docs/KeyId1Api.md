# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DisablesAValidationKey**](KeyId1Api.md#DisablesAValidationKey) | **Patch** /key_link/validation_keys/{keyId} | Disables a validation key
[**GetAValidationKeyByKeyid**](KeyId1Api.md#GetAValidationKeyByKeyid) | **Get** /key_link/validation_keys/{keyId} | Get a validation key by &#x60;keyId&#x60;

# **DisablesAValidationKey**
> InlineResponse20052 DisablesAValidationKey(ctx, keyId, optional)
Disables a validation key

Allows disabling validation key even if it has not expired yet. It is not allowed to enable the validation key back. Another key has to be used for future validations.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **keyId** | **string**| (Required) The unique identifier for the validation key provided by Fireblocks | 
 **optional** | ***KeyId1ApiDisablesAValidationKeyOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a KeyId1ApiDisablesAValidationKeyOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of ValidationKeysKeyIdBody**](ValidationKeysKeyIdBody.md)|  | 

### Return type

[**InlineResponse20052**](inline_response_200_52.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetAValidationKeyByKeyid**
> InlineResponse20052 GetAValidationKeyByKeyid(ctx, keyId)
Get a validation key by `keyId`

Returns a validation key if it exists, identified by the specified `keyId`.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **keyId** | **string**| (Required) The unique identifier for the validation key provided by Fireblocks | 

### Return type

[**InlineResponse20052**](inline_response_200_52.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


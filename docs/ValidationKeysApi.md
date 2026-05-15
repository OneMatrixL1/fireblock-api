# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AddANewValidationKey**](ValidationKeysApi.md#AddANewValidationKey) | **Post** /key_link/validation_keys | Add a new validation key
[**DisablesAValidationKey**](ValidationKeysApi.md#DisablesAValidationKey) | **Patch** /key_link/validation_keys/{keyId} | Disables a validation key
[**GetAValidationKeyByKeyid**](ValidationKeysApi.md#GetAValidationKeyByKeyid) | **Get** /key_link/validation_keys/{keyId} | Get a validation key by &#x60;keyId&#x60;
[**GetListOfRegisteredValidationKeys**](ValidationKeysApi.md#GetListOfRegisteredValidationKeys) | **Get** /key_link/validation_keys | Get list of registered validation keys

# **AddANewValidationKey**
> InlineResponse2016 AddANewValidationKey(ctx, optional)
Add a new validation key

Adds a new validation key used to validate signing keys. The new validation key will undergo an approval process by the workspace quorum.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***ValidationKeysApiAddANewValidationKeyOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ValidationKeysApiAddANewValidationKeyOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of KeyLinkValidationKeysBody**](KeyLinkValidationKeysBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2016**](inline_response_201_6.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **DisablesAValidationKey**
> InlineResponse20052 DisablesAValidationKey(ctx, keyId, optional)
Disables a validation key

Allows disabling validation key even if it has not expired yet. It is not allowed to enable the validation key back. Another key has to be used for future validations.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **keyId** | **string**| (Required) The unique identifier for the validation key provided by Fireblocks | 
 **optional** | ***ValidationKeysApiDisablesAValidationKeyOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ValidationKeysApiDisablesAValidationKeyOpts struct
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

# **GetListOfRegisteredValidationKeys**
> InlineResponse20053 GetListOfRegisteredValidationKeys(ctx, optional)
Get list of registered validation keys

Returns the list of validation keys in the workspace

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***ValidationKeysApiGetListOfRegisteredValidationKeysOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ValidationKeysApiGetListOfRegisteredValidationKeysOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pageCursor** | **optional.String**| Cursor to the next page | 
 **pageSize** | **optional.String**| Amount of results to return in the next page | 
 **sortBy** | **optional.String**| Field(s) to use for sorting | 
 **order** | **optional.String**| Is the order ascending or descending | 

### Return type

[**InlineResponse20053**](inline_response_200_53.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


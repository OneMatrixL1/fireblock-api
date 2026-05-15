# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AddANewSigningKey**](KeyLinkApi.md#AddANewSigningKey) | **Post** /key_link/signing_keys | Add a new signing key
[**AddANewValidationKey**](KeyLinkApi.md#AddANewValidationKey) | **Post** /key_link/validation_keys | Add a new validation key
[**DisablesAValidationKey**](KeyLinkApi.md#DisablesAValidationKey) | **Patch** /key_link/validation_keys/{keyId} | Disables a validation key
[**GetASigningKeyByKeyid**](KeyLinkApi.md#GetASigningKeyByKeyid) | **Get** /key_link/signing_keys/{keyId} | Get a signing key by &#x60;keyId&#x60;
[**GetAValidationKeyByKeyid**](KeyLinkApi.md#GetAValidationKeyByKeyid) | **Get** /key_link/validation_keys/{keyId} | Get a validation key by &#x60;keyId&#x60;
[**GetListOfRegisteredValidationKeys**](KeyLinkApi.md#GetListOfRegisteredValidationKeys) | **Get** /key_link/validation_keys | Get list of registered validation keys
[**GetListOfSigningKeys**](KeyLinkApi.md#GetListOfSigningKeys) | **Get** /key_link/signing_keys | Get list of signing keys
[**ModifyTheSigningKeyid**](KeyLinkApi.md#ModifyTheSigningKeyid) | **Patch** /key_link/signing_keys/{keyId} | Modify the signing keyId
[**SetAgentUserId**](KeyLinkApi.md#SetAgentUserId) | **Patch** /key_link/signing_keys/{keyId}/agent_user_id | Set agent user id

# **AddANewSigningKey**
> InlineResponse20050 AddANewSigningKey(ctx, optional)
Add a new signing key

Adds a new signing key to the workspace. The added key will be linked to the specific Fireblocks agent user ID. The same user will receive the proof of ownership message to be signed, and upon successful proof, the key will become enabled.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***KeyLinkApiAddANewSigningKeyOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a KeyLinkApiAddANewSigningKeyOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of KeyLinkSigningKeysBody**](KeyLinkSigningKeysBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20050**](inline_response_200_50.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **AddANewValidationKey**
> InlineResponse2016 AddANewValidationKey(ctx, optional)
Add a new validation key

Adds a new validation key used to validate signing keys. The new validation key will undergo an approval process by the workspace quorum.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***KeyLinkApiAddANewValidationKeyOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a KeyLinkApiAddANewValidationKeyOpts struct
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
 **optional** | ***KeyLinkApiDisablesAValidationKeyOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a KeyLinkApiDisablesAValidationKeyOpts struct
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

# **GetASigningKeyByKeyid**
> InlineResponse20050 GetASigningKeyByKeyid(ctx, keyId)
Get a signing key by `keyId`

Returns a signing key if it exists, identified by the specified `keyId`.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **keyId** | **string**| (Required) The unique identifier for the signing key provided by Fireblocks | 

### Return type

[**InlineResponse20050**](inline_response_200_50.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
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
 **optional** | ***KeyLinkApiGetListOfRegisteredValidationKeysOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a KeyLinkApiGetListOfRegisteredValidationKeysOpts struct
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

# **GetListOfSigningKeys**
> InlineResponse20051 GetListOfSigningKeys(ctx, optional)
Get list of signing keys

Returns the list of signing keys in the workspace

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***KeyLinkApiGetListOfSigningKeysOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a KeyLinkApiGetListOfSigningKeysOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pageCursor** | **optional.String**| Cursor to the next page | 
 **pageSize** | **optional.String**| Amount of results to return in the next page | 
 **sortBy** | **optional.String**| Field(s) to use for sorting | 
 **order** | **optional.String**| Is the order ascending or descending | 
 **vaultAccountId** | **optional.String**| Return keys assigned to a specific vault | 
 **agentUserId** | **optional.String**| Return keys associated with a specific agent user | 
 **algorithm** | **optional.String**| Return only keys with a specific algorithm | 
 **enabled** | **optional.String**| Return keys that have been proof of ownership | 
 **available** | **optional.String**| Return keys that are proof of ownership but not assigned. Available filter can be used only when vaultAccountId and enabled filters are not set | 
 **isAssigned** | **optional.String**| Return keys that are assigned to a vault account | 
 **keyPrefix** | **optional.String**| A case-insensitive prefix filter that matches records where either keyId or signingDeviceKeyID starts with the specified value. | 

### Return type

[**InlineResponse20051**](inline_response_200_51.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ModifyTheSigningKeyid**
> InlineResponse20050 ModifyTheSigningKeyid(ctx, keyId, optional)
Modify the signing keyId

Allows assigning the signing key to a vault account, if it hasn't been assigned to any other vault accounts yet.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **keyId** | **string**| (Required) The unique identifier for the signing key provided by Fireblocks | 
 **optional** | ***KeyLinkApiModifyTheSigningKeyidOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a KeyLinkApiModifyTheSigningKeyidOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of SigningKeysKeyIdBody**](SigningKeysKeyIdBody.md)|  | 

### Return type

[**InlineResponse20050**](inline_response_200_50.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **SetAgentUserId**
> SetAgentUserId(ctx, keyId, optional)
Set agent user id

Can modify existing signing key id if the key is not enabled. The change done in background and will be visible once applied. If key is already enabled (after proof of ownership) the user cannot be changed.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **keyId** | **string**| (Required) The unique identifier for the signing key provided by Fireblocks | 
 **optional** | ***KeyLinkApiSetAgentUserIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a KeyLinkApiSetAgentUserIdOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of KeyIdAgentUserIdBody**](KeyIdAgentUserIdBody.md)|  | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


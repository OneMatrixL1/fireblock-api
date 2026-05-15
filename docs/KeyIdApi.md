# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetASigningKeyByKeyid**](KeyIdApi.md#GetASigningKeyByKeyid) | **Get** /key_link/signing_keys/{keyId} | Get a signing key by &#x60;keyId&#x60;
[**ModifyTheSigningKeyid**](KeyIdApi.md#ModifyTheSigningKeyid) | **Patch** /key_link/signing_keys/{keyId} | Modify the signing keyId
[**SetAgentUserId**](KeyIdApi.md#SetAgentUserId) | **Patch** /key_link/signing_keys/{keyId}/agent_user_id | Set agent user id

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

# **ModifyTheSigningKeyid**
> InlineResponse20050 ModifyTheSigningKeyid(ctx, keyId, optional)
Modify the signing keyId

Allows assigning the signing key to a vault account, if it hasn't been assigned to any other vault accounts yet.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **keyId** | **string**| (Required) The unique identifier for the signing key provided by Fireblocks | 
 **optional** | ***KeyIdApiModifyTheSigningKeyidOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a KeyIdApiModifyTheSigningKeyidOpts struct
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
 **optional** | ***KeyIdApiSetAgentUserIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a KeyIdApiSetAgentUserIdOpts struct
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


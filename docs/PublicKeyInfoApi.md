# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetAnAssetSPublicKey**](PublicKeyInfoApi.md#GetAnAssetSPublicKey) | **Get** /vault/accounts/{vaultAccountId}/{assetId}/{change}/{addressIndex}/public_key_info | Get an asset&#x27;s public key

# **GetAnAssetSPublicKey**
> InlineResponse2008 GetAnAssetSPublicKey(ctx, vaultAccountId, assetId, change, addressIndex, optional)
Get an asset's public key

Get the public key information for a specific asset in a vault account. </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required)  | 
  **assetId** | **string**| (Required)  | 
  **change** | **string**| (Required)  | 
  **addressIndex** | **string**| (Required)  | 
 **optional** | ***PublicKeyInfoApiGetAnAssetSPublicKeyOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a PublicKeyInfoApiGetAnAssetSPublicKeyOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




 **compressed** | **optional.String**|  | 

### Return type

[**InlineResponse2008**](inline_response_200_8.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


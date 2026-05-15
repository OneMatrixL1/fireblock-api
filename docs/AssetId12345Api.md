# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AddAnAssetToAnInternalWallet**](AssetId12345Api.md#AddAnAssetToAnInternalWallet) | **Post** /internal_wallets/{walletId}/{assetId} | Add an asset to an internal wallet
[**DeleteAWhitelistedAddress**](AssetId12345Api.md#DeleteAWhitelistedAddress) | **Delete** /internal_wallets/{walletId}/{assetId} | Delete a whitelisted address
[**GetAnAssetFromAnInternalWallet**](AssetId12345Api.md#GetAnAssetFromAnInternalWallet) | **Get** /internal_wallets/{walletId}/{assetId} | Get an asset from an internal wallet

# **AddAnAssetToAnInternalWallet**
> InlineResponse20047 AddAnAssetToAnInternalWallet(ctx, walletId, assetId, optional)
Add an asset to an internal wallet

Adds an asset to an existing internal wallet.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) The ID of the wallet | 
  **assetId** | **string**| (Required) The ID of the asset to delete | 
 **optional** | ***AssetId12345ApiAddAnAssetToAnInternalWalletOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AssetId12345ApiAddAnAssetToAnInternalWalletOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **body** | [**optional.Interface of WalletIdAssetIdBody**](WalletIdAssetIdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20047**](inline_response_200_47.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **DeleteAWhitelistedAddress**
> DeleteAWhitelistedAddress(ctx, walletId, assetId)
Delete a whitelisted address

Deletes a whitelisted address (for an asset) from an internal wallet.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) The ID of the wallet | 
  **assetId** | **string**| (Required) The ID of the asset to delete | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetAnAssetFromAnInternalWallet**
> InlineResponse20047 GetAnAssetFromAnInternalWallet(ctx, walletId, assetId)
Get an asset from an internal wallet

Returns information for an asset in an internal wallet.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) The ID of the wallet | 
  **assetId** | **string**| (Required) The ID of the asset to delete | 

### Return type

[**InlineResponse20047**](inline_response_200_47.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


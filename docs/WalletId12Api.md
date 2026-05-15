# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AddAnAssetToAnInternalWallet**](WalletId12Api.md#AddAnAssetToAnInternalWallet) | **Post** /internal_wallets/{walletId}/{assetId} | Add an asset to an internal wallet
[**DeleteAWhitelistedAddress**](WalletId12Api.md#DeleteAWhitelistedAddress) | **Delete** /internal_wallets/{walletId}/{assetId} | Delete a whitelisted address
[**DeleteAnInternalWallet**](WalletId12Api.md#DeleteAnInternalWallet) | **Delete** /internal_wallets/{walletId} | Delete an internal wallet
[**GetAnAssetFromAnInternalWallet**](WalletId12Api.md#GetAnAssetFromAnInternalWallet) | **Get** /internal_wallets/{walletId}/{assetId} | Get an asset from an internal wallet
[**GetAssetsForInternalWallet**](WalletId12Api.md#GetAssetsForInternalWallet) | **Get** /internal_wallets/{walletId} | Get assets for internal wallet
[**ListAssetsInAnInternalWalletPaginated**](WalletId12Api.md#ListAssetsInAnInternalWalletPaginated) | **Get** /internal_wallets/{walletId}/assets | List assets in an internal wallet (Paginated)
[**SetAnAmlKytCustomerReferenceIdForInternalWallet**](WalletId12Api.md#SetAnAmlKytCustomerReferenceIdForInternalWallet) | **Post** /internal_wallets/{walletId}/set_customer_ref_id | Set an AML/KYT customer reference ID for internal wallet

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
 **optional** | ***WalletId12ApiAddAnAssetToAnInternalWalletOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WalletId12ApiAddAnAssetToAnInternalWalletOpts struct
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

# **DeleteAnInternalWallet**
> DeleteAnInternalWallet(ctx, walletId)
Delete an internal wallet

Deletes an internal wallet by ID.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) The ID of the wallet to delete | 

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

# **GetAssetsForInternalWallet**
> InlineResponse20048 GetAssetsForInternalWallet(ctx, walletId)
Get assets for internal wallet

Returns information for an internal wallet.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) The ID of the wallet to delete | 

### Return type

[**InlineResponse20048**](inline_response_200_48.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ListAssetsInAnInternalWalletPaginated**
> InlineResponse20046 ListAssetsInAnInternalWalletPaginated(ctx, walletId, optional)
List assets in an internal wallet (Paginated)

Returns a paginated response of assets in an internal wallet.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) The ID of the internal wallet to return assets for | 
 **optional** | ***WalletId12ApiListAssetsInAnInternalWalletPaginatedOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WalletId12ApiListAssetsInAnInternalWalletPaginatedOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **pageSize** | **optional.String**|  | 
 **pageCursor** | **optional.String**|  | 

### Return type

[**InlineResponse20046**](inline_response_200_46.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **SetAnAmlKytCustomerReferenceIdForInternalWallet**
> SetAnAmlKytCustomerReferenceIdForInternalWallet(ctx, walletId, optional)
Set an AML/KYT customer reference ID for internal wallet

Sets an AML/KYT customer reference ID for the specific internal wallet.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) The wallet ID | 
 **optional** | ***WalletId12ApiSetAnAmlKytCustomerReferenceIdForInternalWalletOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WalletId12ApiSetAnAmlKytCustomerReferenceIdForInternalWalletOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of WalletIdSetCustomerRefIdBody**](WalletIdSetCustomerRefIdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


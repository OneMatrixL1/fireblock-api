# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AddAssetToAccount**](Accounts1Api.md#AddAssetToAccount) | **Post** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId} | Add asset to account
[**CreateANewAccount**](Accounts1Api.md#CreateANewAccount) | **Post** /ncw/wallets/{walletId}/accounts | Create a new account
[**GetAAccount**](Accounts1Api.md#GetAAccount) | **Get** /ncw/wallets/{walletId}/accounts/{accountId} | Get a account
[**GetThePublicKeyOfAnAsset**](Accounts1Api.md#GetThePublicKeyOfAnAsset) | **Get** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId}/{change}/{addressIndex}/public_key_info | Get the public key of an asset
[**RefreshAssetBalance**](Accounts1Api.md#RefreshAssetBalance) | **Put** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId}/balance | Refresh asset balance
[**RetrieveAsset**](Accounts1Api.md#RetrieveAsset) | **Get** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId} | Retrieve asset
[**RetrieveAssetAddresses**](Accounts1Api.md#RetrieveAssetAddresses) | **Get** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId}/addresses | Retrieve asset addresses
[**RetrieveAssetBalance**](Accounts1Api.md#RetrieveAssetBalance) | **Get** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId}/balance | Retrieve asset balance
[**RetrieveAssets**](Accounts1Api.md#RetrieveAssets) | **Get** /ncw/wallets/{walletId}/accounts/{accountId}/assets | Retrieve assets

# **AddAssetToAccount**
> InlineResponse2013 AddAssetToAccount(ctx, walletId, accountId, assetId, optional)
Add asset to account

Get the addresses of a specific asset, under a specific account, under a specific Non Custodial Wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 
  **accountId** | **string**| (Required) The ID of the account | 
  **assetId** | **string**| (Required) The ID of the asset | 
 **optional** | ***Accounts1ApiAddAssetToAccountOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Accounts1ApiAddAssetToAccountOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2013**](inline_response_201_3.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **CreateANewAccount**
> InlineResponse20021 CreateANewAccount(ctx, walletId, optional)
Create a new account

Create a new account under a specific Non Custodial Wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 
 **optional** | ***Accounts1ApiCreateANewAccountOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Accounts1ApiCreateANewAccountOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20021**](inline_response_200_21.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetAAccount**
> InlineResponse20021 GetAAccount(ctx, walletId, accountId)
Get a account

Get a specific account under a specific Non Custodial Wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) WalletId | 
  **accountId** | **string**| (Required) The ID of the account | 

### Return type

[**InlineResponse20021**](inline_response_200_21.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetThePublicKeyOfAnAsset**
> InlineResponse2008 GetThePublicKeyOfAnAsset(ctx, walletId, accountId, assetId, change, addressIndex, optional)
Get the public key of an asset

Gets the public key of an asset associated with a specific account within a Non-Custodial Wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) The ID of the Non-Custodial wallet | 
  **accountId** | **string**| (Required) The ID of the account | 
  **assetId** | **string**| (Required) The ID of the asset | 
  **change** | **string**| (Required) BIP44 derivation path - change value | 
  **addressIndex** | **string**| (Required) BIP44 derivation path - index value | 
 **optional** | ***Accounts1ApiGetThePublicKeyOfAnAssetOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Accounts1ApiGetThePublicKeyOfAnAssetOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------





 **compressed** | **optional.String**| Compressed/Uncompressed public key format | 
 **xEndUserWalletId** | **optional.String**| (Required) Unique ID of the End-User wallet to the API request. Required for end-user wallet operations. | 

### Return type

[**InlineResponse2008**](inline_response_200_8.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **RefreshAssetBalance**
> InlineResponse20018 RefreshAssetBalance(ctx, walletId, accountId, assetId, optional)
Refresh asset balance

Refresh the balance of an asset in a specific account

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 
  **accountId** | **string**| (Required) The ID of the account | 
  **assetId** | **string**| (Required) The ID of the asset | 
 **optional** | ***Accounts1ApiRefreshAssetBalanceOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Accounts1ApiRefreshAssetBalanceOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20018**](inline_response_200_18.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **RetrieveAsset**
> InlineResponse20020 RetrieveAsset(ctx, walletId, accountId, assetId)
Retrieve asset

Get asset under a specific account, under a specific Non Custodial Wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 
  **accountId** | **string**| (Required) The ID of the account | 
  **assetId** | **string**| (Required) The ID of the asset | 

### Return type

[**InlineResponse20020**](inline_response_200_20.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **RetrieveAssetAddresses**
> InlineResponse20019 RetrieveAssetAddresses(ctx, walletId, accountId, assetId, optional)
Retrieve asset addresses

Get the addresses of a specific asset, under a specific account, under a specific Non Custodial Wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 
  **accountId** | **string**| (Required) The ID of the account | 
  **assetId** | **string**| (Required) The ID of the asset | 
 **optional** | ***Accounts1ApiRetrieveAssetAddressesOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Accounts1ApiRetrieveAssetAddressesOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **pageCursor** | **optional.String**| Cursor to the next page | 
 **pageSize** | **optional.String**| Items per page | 
 **sort** | **optional.String**| Sort by address | 
 **order** | **optional.String**| Is the order ascending or descending | 
 **enabled** | **optional.String**| Enabled | 

### Return type

[**InlineResponse20019**](inline_response_200_19.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **RetrieveAssetBalance**
> InlineResponse20018 RetrieveAssetBalance(ctx, walletId, accountId, assetId)
Retrieve asset balance

Get balance for specific asset, under a specific account

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 
  **accountId** | **string**| (Required) The ID of the account | 
  **assetId** | **string**| (Required) The ID of the asset | 

### Return type

[**InlineResponse20018**](inline_response_200_18.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **RetrieveAssets**
> InlineResponse20017 RetrieveAssets(ctx, walletId, accountId, optional)
Retrieve assets

Retrieve assets for a specific account under a specific Non Custodial Wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 
  **accountId** | **string**| (Required) The ID of the account | 
 **optional** | ***Accounts1ApiRetrieveAssetsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Accounts1ApiRetrieveAssetsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **sort** | **optional.String**| Sort by fields | 
 **pageCursor** | **optional.String**| Cursor to the next page | 
 **pageSize** | **optional.String**| Amount of results to return in the next page | 
 **order** | **optional.String**| Is the order ascending or descending | 

### Return type

[**InlineResponse20017**](inline_response_200_17.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


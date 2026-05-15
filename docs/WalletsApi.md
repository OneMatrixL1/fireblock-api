# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AddAssetToAccount**](WalletsApi.md#AddAssetToAccount) | **Post** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId} | Add asset to account
[**AssignAWallet**](WalletsApi.md#AssignAWallet) | **Post** /ncw/wallets/{walletId}/assign | Assign a wallet
[**CreateANewAccount**](WalletsApi.md#CreateANewAccount) | **Post** /ncw/wallets/{walletId}/accounts | Create a new account
[**CreateANewWallet**](WalletsApi.md#CreateANewWallet) | **Post** /ncw/wallets | Create a new wallet
[**GetAAccount**](WalletsApi.md#GetAAccount) | **Get** /ncw/wallets/{walletId}/accounts/{accountId} | Get a account
[**GetAWallet**](WalletsApi.md#GetAWallet) | **Get** /ncw/wallets/{walletId} | Get a wallet
[**GetDeviceKeySetupState**](WalletsApi.md#GetDeviceKeySetupState) | **Get** /ncw/wallets/{walletId}/devices/{deviceId}/setup_status | Get device key setup state
[**GetEmbeddedWalletDevice**](WalletsApi.md#GetEmbeddedWalletDevice) | **Get** /ncw/wallets/{walletId}/devices/{deviceId} | Get Embedded Wallet Device
[**GetRegisteredDevicesPaginated**](WalletsApi.md#GetRegisteredDevicesPaginated) | **Get** /ncw/wallets/{walletId}/devices_paginated | Get registered devices - paginated
[**GetThePublicKeyForADerivationPath1**](WalletsApi.md#GetThePublicKeyForADerivationPath1) | **Get** /ncw/wallets/{walletId}/public_key_info | Get the public key for a derivation path
[**GetThePublicKeyOfAnAsset**](WalletsApi.md#GetThePublicKeyOfAnAsset) | **Get** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId}/{change}/{addressIndex}/public_key_info | Get the public key of an asset
[**GetWalletKeySetupState**](WalletsApi.md#GetWalletKeySetupState) | **Get** /ncw/wallets/{walletId}/setup_status | Get wallet key setup state
[**GetWalletLatestBackupDetails**](WalletsApi.md#GetWalletLatestBackupDetails) | **Get** /ncw/wallets/{walletId}/backup/latest | Get wallet Latest Backup details
[**ListWallets**](WalletsApi.md#ListWallets) | **Get** /ncw/wallets | List wallets
[**RefreshAssetBalance**](WalletsApi.md#RefreshAssetBalance) | **Put** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId}/balance | Refresh asset balance
[**RetrieveAsset**](WalletsApi.md#RetrieveAsset) | **Get** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId} | Retrieve asset
[**RetrieveAssetAddresses**](WalletsApi.md#RetrieveAssetAddresses) | **Get** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId}/addresses | Retrieve asset addresses
[**RetrieveAssetBalance**](WalletsApi.md#RetrieveAssetBalance) | **Get** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId}/balance | Retrieve asset balance
[**RetrieveAssets**](WalletsApi.md#RetrieveAssets) | **Get** /ncw/wallets/{walletId}/accounts/{accountId}/assets | Retrieve assets
[**RetrieveSupportedAssets**](WalletsApi.md#RetrieveSupportedAssets) | **Get** /ncw/wallets/supported_assets | Retrieve supported assets
[**UpdateDeviceStatus**](WalletsApi.md#UpdateDeviceStatus) | **Patch** /ncw/wallets/{walletId}/devices/{deviceId}/status | Update device status
[**UpdateWalletStatus**](WalletsApi.md#UpdateWalletStatus) | **Patch** /ncw/wallets/{walletId}/status | Update wallet status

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
 **optional** | ***WalletsApiAddAssetToAccountOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WalletsApiAddAssetToAccountOpts struct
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

# **AssignAWallet**
> InlineResponse2012 AssignAWallet(ctx, walletId, optional)
Assign a wallet

Assign a specific Non Custodial Wallet to a user

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 
 **optional** | ***WalletsApiAssignAWalletOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WalletsApiAssignAWalletOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2012**](inline_response_201_2.md)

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
 **optional** | ***WalletsApiCreateANewAccountOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WalletsApiCreateANewAccountOpts struct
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

# **CreateANewWallet**
> InlineResponse2012 CreateANewWallet(ctx, optional)
Create a new wallet

Create new Non Custodial Wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***WalletsApiCreateANewWalletOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WalletsApiCreateANewWalletOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2012**](inline_response_201_2.md)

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

# **GetAWallet**
> InlineResponse2012 GetAWallet(ctx, walletId)
Get a wallet

Get a wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 

### Return type

[**InlineResponse2012**](inline_response_201_2.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetDeviceKeySetupState**
> InlineResponse20023 GetDeviceKeySetupState(ctx, walletId, deviceId)
Get device key setup state

Get the state of the specific device setup key under a specific Non Custodial Wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 
  **deviceId** | **string**| (Required) Device Id | 

### Return type

[**InlineResponse20023**](inline_response_200_23.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetEmbeddedWalletDevice**
> InlineResponse20024 GetEmbeddedWalletDevice(ctx, walletId, deviceId)
Get Embedded Wallet Device

Get specific device for a specific s Wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 
  **deviceId** | **string**| (Required) Device Id | 

### Return type

[**InlineResponse20024**](inline_response_200_24.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetRegisteredDevicesPaginated**
> InlineResponse20025 GetRegisteredDevicesPaginated(ctx, walletId, optional)
Get registered devices - paginated

Get a paginated list of registered devices for a specific Non Custodial Wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 
 **optional** | ***WalletsApiGetRegisteredDevicesPaginatedOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WalletsApiGetRegisteredDevicesPaginatedOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **sort** | **optional.String**| Sort by fields | 
 **pageCursor** | **optional.String**| Cursor to the next page | 
 **pageSize** | **optional.String**| Amount of results to return in the next page | 
 **order** | **optional.String**| Is the order ascending or descending | 

### Return type

[**InlineResponse20025**](inline_response_200_25.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetThePublicKeyForADerivationPath1**
> InlineResponse2008 GetThePublicKeyForADerivationPath1(ctx, walletId, optional)
Get the public key for a derivation path

Gets the public key information based on derivation path and signing algorithm within a Non-Custodial Wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) The ID of the Non-Custodial wallet | 
 **optional** | ***WalletsApiGetThePublicKeyForADerivationPath1Opts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WalletsApiGetThePublicKeyForADerivationPath1Opts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **derivationPath** | **optional.String**| (Required) An array of integers (passed as JSON stringified array) representing the full BIP44 derivation path of the requested public key.  The first element must always be 44.  | 
 **algorithm** | **optional.String**| (Required) Elliptic Curve | 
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
 **optional** | ***WalletsApiGetThePublicKeyOfAnAssetOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WalletsApiGetThePublicKeyOfAnAssetOpts struct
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

# **GetWalletKeySetupState**
> InlineResponse20026 GetWalletKeySetupState(ctx, walletId)
Get wallet key setup state

Get the key setup state for a specific Non Custodial Wallet, including required algorithms and device setup status

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 

### Return type

[**InlineResponse20026**](inline_response_200_26.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetWalletLatestBackupDetails**
> InlineResponse20022 GetWalletLatestBackupDetails(ctx, walletId)
Get wallet Latest Backup details

Get wallet Latest Backup details, including the deviceId, and backup time

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 

### Return type

[**InlineResponse20022**](inline_response_200_22.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ListWallets**
> InlineResponse20027 ListWallets(ctx, optional)
List wallets

Get all Non Custodial Wallets

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***WalletsApiListWalletsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WalletsApiListWalletsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pageCursor** | **optional.String**| Next page cursor to fetch | 
 **pageSize** | **optional.String**| Items per page | 
 **sort** | **optional.String**| Field(s) to use for sorting | 
 **order** | **optional.String**| Is the order ascending or descending | 
 **enabled** | **optional.String**| Enabled Wallets | 

### Return type

[**InlineResponse20027**](inline_response_200_27.md)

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
 **optional** | ***WalletsApiRefreshAssetBalanceOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WalletsApiRefreshAssetBalanceOpts struct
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
 **optional** | ***WalletsApiRetrieveAssetAddressesOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WalletsApiRetrieveAssetAddressesOpts struct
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
 **optional** | ***WalletsApiRetrieveAssetsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WalletsApiRetrieveAssetsOpts struct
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

# **RetrieveSupportedAssets**
> InlineResponse20017 RetrieveSupportedAssets(ctx, optional)
Retrieve supported assets

Get all the available supported assets for the Non-Custodial Wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***WalletsApiRetrieveSupportedAssetsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WalletsApiRetrieveSupportedAssetsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pageCursor** | **optional.String**| Next page cursor to fetch | 
 **pageSize** | **optional.String**| Items per page | 
 **onlyBaseAssets** | **optional.String**| Only base assets | 

### Return type

[**InlineResponse20017**](inline_response_200_17.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **UpdateDeviceStatus**
> UpdateDeviceStatus(ctx, walletId, deviceId, optional)
Update device status

Update the enabled/disabled status of a specific device for a Non Custodial Wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 
  **deviceId** | **string**| (Required) Device Id | 
 **optional** | ***WalletsApiUpdateDeviceStatusOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WalletsApiUpdateDeviceStatusOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **body** | [**optional.Interface of DeviceIdStatusBody**](DeviceIdStatusBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **UpdateWalletStatus**
> UpdateWalletStatus(ctx, walletId, optional)
Update wallet status

Update the enabled/disabled status of a specific Non Custodial Wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 
 **optional** | ***WalletsApiUpdateWalletStatusOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WalletsApiUpdateWalletStatusOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of WalletIdStatusBody**](WalletIdStatusBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


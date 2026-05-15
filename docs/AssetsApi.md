# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetAssetBalanceForChosenAssets**](AssetsApi.md#GetAssetBalanceForChosenAssets) | **Get** /vault/assets | Get asset balance for chosen assets
[**GetVaultBalanceByAnAsset**](AssetsApi.md#GetVaultBalanceByAnAsset) | **Get** /vault/assets/{assetId} | Get vault balance by an asset

# **GetAssetBalanceForChosenAssets**
> []VaultaccountsAssets GetAssetBalanceForChosenAssets(ctx, optional)
Get asset balance for chosen assets

Gets the assets amount summary for all accounts or filtered accounts.  </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***AssetsApiGetAssetBalanceForChosenAssetsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AssetsApiGetAssetBalanceForChosenAssetsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **accountNamePrefix** | **optional.String**|  | 
 **accountNameSuffix** | **optional.String**|  | 

### Return type

[**[]VaultaccountsAssets**](vaultaccounts_assets.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetVaultBalanceByAnAsset**
> InlineResponse2001 GetVaultBalanceByAnAsset(ctx, assetId)
Get vault balance by an asset

Get the total balance of an asset across all the vault accounts.  </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **assetId** | **string**| (Required)  | 

### Return type

[**InlineResponse2001**](inline_response_200_1.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


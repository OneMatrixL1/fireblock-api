# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AddAnAssetToAnExternalWallet**](WalletId123Api.md#AddAnAssetToAnExternalWallet) | **Post** /external_wallets/{walletId}/{assetId} | Add an asset to an external wallet.
[**DeleteAnAssetFromAnExternalWallet**](WalletId123Api.md#DeleteAnAssetFromAnExternalWallet) | **Delete** /external_wallets/{walletId}/{assetId} | Delete an asset from an external wallet
[**DeleteAnExternalWallet**](WalletId123Api.md#DeleteAnExternalWallet) | **Delete** /external_wallets/{walletId} | Delete an external wallet
[**FindAnExternalWallet**](WalletId123Api.md#FindAnExternalWallet) | **Get** /external_wallets/{walletId} | Find an external wallet
[**GetAnAssetFromAnExternalWallet**](WalletId123Api.md#GetAnAssetFromAnExternalWallet) | **Get** /external_wallets/{walletId}/{assetId} | Get an asset from an external wallet
[**SetAnAmlCustomerReferenceIdForAnExternalWallet**](WalletId123Api.md#SetAnAmlCustomerReferenceIdForAnExternalWallet) | **Post** /external_wallets/{walletId}/set_customer_ref_id | Set an AML customer reference ID for an external wallet

# **AddAnAssetToAnExternalWallet**
> InlineResponse20055 AddAnAssetToAnExternalWallet(ctx, walletId, assetId, optional)
Add an asset to an external wallet.

Adds an asset to an existing external wallet. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) The ID of the wallet | 
  **assetId** | **string**| (Required) The ID of the asset to delete | 
 **optional** | ***WalletId123ApiAddAnAssetToAnExternalWalletOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WalletId123ApiAddAnAssetToAnExternalWalletOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **body** | [**optional.Interface of WalletIdAssetIdBody1**](WalletIdAssetIdBody1.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20055**](inline_response_200_55.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **DeleteAnAssetFromAnExternalWallet**
> DeleteAnAssetFromAnExternalWallet(ctx, walletId, assetId)
Delete an asset from an external wallet

Deletes an external wallet asset by ID. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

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

# **DeleteAnExternalWallet**
> DeleteAnExternalWallet(ctx, walletId)
Delete an external wallet

Deletes an external wallet by ID. External Wallet is a whitelisted address of a wallet that belongs to your users/counterparties. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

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

# **FindAnExternalWallet**
> InlineResponse20048 FindAnExternalWallet(ctx, walletId)
Find an external wallet

Returns an external wallet by ID. External Wallet is a whitelisted address of a wallet that belongs to your users/counterparties. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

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

# **GetAnAssetFromAnExternalWallet**
> InlineResponse20055 GetAnAssetFromAnExternalWallet(ctx, walletId, assetId)
Get an asset from an external wallet

Returns an external wallet by wallet ID and asset ID. External Wallet is a whitelisted address of a wallet that belongs to your users/counterparties. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) The ID of the wallet | 
  **assetId** | **string**| (Required) The ID of the asset to delete | 

### Return type

[**InlineResponse20055**](inline_response_200_55.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **SetAnAmlCustomerReferenceIdForAnExternalWallet**
> SetAnAmlCustomerReferenceIdForAnExternalWallet(ctx, walletId, optional)
Set an AML customer reference ID for an external wallet

Sets an AML/KYT customer reference ID for the specific external wallet. External Wallet is a whitelisted address of a wallet that belongs to your users/counterparties. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) The wallet ID | 
 **optional** | ***WalletId123ApiSetAnAmlCustomerReferenceIdForAnExternalWalletOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a WalletId123ApiSetAnAmlCustomerReferenceIdForAnExternalWalletOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of WalletIdSetCustomerRefIdBody1**](WalletIdSetCustomerRefIdBody1.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


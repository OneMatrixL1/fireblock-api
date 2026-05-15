# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetThePublicKeyForADerivationPath1**](PublicKeyInfo123Api.md#GetThePublicKeyForADerivationPath1) | **Get** /ncw/wallets/{walletId}/public_key_info | Get the public key for a derivation path

# **GetThePublicKeyForADerivationPath1**
> InlineResponse2008 GetThePublicKeyForADerivationPath1(ctx, walletId, optional)
Get the public key for a derivation path

Gets the public key information based on derivation path and signing algorithm within a Non-Custodial Wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) The ID of the Non-Custodial wallet | 
 **optional** | ***PublicKeyInfo123ApiGetThePublicKeyForADerivationPath1Opts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a PublicKeyInfo123ApiGetThePublicKeyForADerivationPath1Opts struct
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


# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ActivateAWalletInAVaultAccount**](ActivateApi.md#ActivateAWalletInAVaultAccount) | **Post** /vault/accounts/{vaultAccountId}/{assetId}/activate | Activate a wallet in a vault account

# **ActivateAWalletInAVaultAccount**
> InlineResponse200 ActivateAWalletInAVaultAccount(ctx, vaultAccountId, assetId, optional)
Activate a wallet in a vault account

Initiates activation for a wallet in a vault account.  Activation is required for tokens that need an on-chain transaction for creation (XLM tokens, SOL tokens etc). </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account to return, or &#x27;default&#x27; for the default vault account | 
  **assetId** | **string**| (Required) The ID of the asset | 
 **optional** | ***ActivateApiActivateAWalletInAVaultAccountOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ActivateApiActivateAWalletInAVaultAccountOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **blockchainWalletType** | **optional.String**| Optional immutable blockchain wallet type to store per tenant+vault | 
 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200**](inline_response_200.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


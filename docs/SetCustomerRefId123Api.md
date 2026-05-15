# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**SetAnAmlCustomerReferenceIdForAnExternalWallet**](SetCustomerRefId123Api.md#SetAnAmlCustomerReferenceIdForAnExternalWallet) | **Post** /external_wallets/{walletId}/set_customer_ref_id | Set an AML customer reference ID for an external wallet

# **SetAnAmlCustomerReferenceIdForAnExternalWallet**
> SetAnAmlCustomerReferenceIdForAnExternalWallet(ctx, walletId, optional)
Set an AML customer reference ID for an external wallet

Sets an AML/KYT customer reference ID for the specific external wallet. External Wallet is a whitelisted address of a wallet that belongs to your users/counterparties. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) The wallet ID | 
 **optional** | ***SetCustomerRefId123ApiSetAnAmlCustomerReferenceIdForAnExternalWalletOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a SetCustomerRefId123ApiSetAnAmlCustomerReferenceIdForAnExternalWalletOpts struct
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


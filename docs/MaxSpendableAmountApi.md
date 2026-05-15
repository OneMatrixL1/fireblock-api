# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetMaxSpendableAmountInATransaction**](MaxSpendableAmountApi.md#GetMaxSpendableAmountInATransaction) | **Get** /vault/accounts/{vaultAccountId}/{assetId}/max_spendable_amount | Get max spendable amount in a transaction

# **GetMaxSpendableAmountInATransaction**
> InlineResponse2005 GetMaxSpendableAmountInATransaction(ctx, vaultAccountId, assetId, optional)
Get max spendable amount in a transaction

**UTXO assets only.**  Retrieve the maximum amount of the specified asset that can be spent in a single transaction from the specified vault account.  **Endpoint Permissions:** Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account, or &#x27;default&#x27; for the default vault account | 
  **assetId** | **string**| (Required) The ID of the asset | 
 **optional** | ***MaxSpendableAmountApiGetMaxSpendableAmountInATransactionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a MaxSpendableAmountApiGetMaxSpendableAmountInATransactionOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **manualSignging** | **optional.String**| False by default. The maximum number of inputs depends if the transaction will be signed by an automated co-signer server or on a mobile device. | 

### Return type

[**InlineResponse2005**](inline_response_200_5.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**FreezeATransaction**](Freeze1Api.md#FreezeATransaction) | **Post** /transactions/{txId}/freeze | Freeze a transaction

# **FreezeATransaction**
> InlineResponse201 FreezeATransaction(ctx, txId, optional)
Freeze a transaction

Freezes a transaction by ID.  Usually used for AML integrations when the incoming funds should be quarantined. For account based assets - the entire amount of the transaction is frozen  For UTXO based assets - all UTXOs of the specified transaction are frozen </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **txId** | **string**| (Required) The ID of the transaction to freeze | 
 **optional** | ***Freeze1ApiFreezeATransactionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Freeze1ApiFreezeATransactionOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xEndUserWalletId** | **optional.String**| Unique ID of the End-User wallet to the API request. Required for end-user wallet operations. | 
 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse201**](inline_response_201.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


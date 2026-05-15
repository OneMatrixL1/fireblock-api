# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**UnfreezeATransaction**](UnfreezeApi.md#UnfreezeATransaction) | **Post** /transactions/{txId}/unfreeze | Unfreeze a transaction

# **UnfreezeATransaction**
> InlineResponse201 UnfreezeATransaction(ctx, txId, optional)
Unfreeze a transaction

Unfreezes a transaction by Fireblocks Transaction ID and makes the transaction available again. </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **txId** | **string**| (Required) The ID of the transaction to unfreeze | 
 **optional** | ***UnfreezeApiUnfreezeATransactionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a UnfreezeApiUnfreezeATransactionOpts struct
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


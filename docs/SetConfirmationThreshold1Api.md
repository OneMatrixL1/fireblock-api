# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**SetConfirmationThresholdByTransactionHash**](SetConfirmationThreshold1Api.md#SetConfirmationThresholdByTransactionHash) | **Post** /txHash/{txHash}/set_confirmation_threshold | Set confirmation threshold by transaction hash

# **SetConfirmationThresholdByTransactionHash**
> InlineResponse20064 SetConfirmationThresholdByTransactionHash(ctx, txHash, optional)
Set confirmation threshold by transaction hash

Overrides the required number of confirmations for transaction completion by transaction hash. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **txHash** | **string**| (Required) The TxHash | 
 **optional** | ***SetConfirmationThreshold1ApiSetConfirmationThresholdByTransactionHashOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a SetConfirmationThreshold1ApiSetConfirmationThresholdByTransactionHashOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of TxHashSetConfirmationThresholdBody**](TxHashSetConfirmationThresholdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20064**](inline_response_200_64.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


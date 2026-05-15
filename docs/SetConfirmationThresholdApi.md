# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**SetConfirmationThresholdByFireblocksTransactionId**](SetConfirmationThresholdApi.md#SetConfirmationThresholdByFireblocksTransactionId) | **Post** /transactions/{txId}/set_confirmation_threshold | Set confirmation threshold by Fireblocks Transaction ID

# **SetConfirmationThresholdByFireblocksTransactionId**
> InlineResponse20064 SetConfirmationThresholdByFireblocksTransactionId(ctx, txId, optional)
Set confirmation threshold by Fireblocks Transaction ID

Overrides the required number of confirmations for transaction completion Fireblocks Transaction ID. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **txId** | **string**| (Required) The ID of the transaction | 
 **optional** | ***SetConfirmationThresholdApiSetConfirmationThresholdByFireblocksTransactionIdOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a SetConfirmationThresholdApiSetConfirmationThresholdByFireblocksTransactionIdOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of TxIdSetConfirmationThresholdBody**](TxIdSetConfirmationThresholdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20064**](inline_response_200_64.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


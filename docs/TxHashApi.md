# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetContractAddressByTransactionHash**](TxHashApi.md#GetContractAddressByTransactionHash) | **Get** /contract_interactions/base_asset_id/{baseAssetId}/tx_hash/{txHash} | Get contract address by transaction hash
[**GetTransactionReceipt**](TxHashApi.md#GetTransactionReceipt) | **Get** /contract_interactions/base_asset_id/{baseAssetId}/tx_hash/{txHash}/receipt | Get transaction receipt
[**SetConfirmationThresholdByTransactionHash**](TxHashApi.md#SetConfirmationThresholdByTransactionHash) | **Post** /txHash/{txHash}/set_confirmation_threshold | Set confirmation threshold by transaction hash
[**SetConfirmationThresholdByTransactionHash_0**](TxHashApi.md#SetConfirmationThresholdByTransactionHash_0) | **Post** /txHash/{txHash}/set_confirmation_threshold | Set confirmation threshold by transaction hash

# **GetContractAddressByTransactionHash**
> InlineResponse200117 GetContractAddressByTransactionHash(ctx, baseAssetId, txHash, optional)
Get contract address by transaction hash

Retrieve the contract address by blockchain native asset ID and transaction hash

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **baseAssetId** | **string**| (Required) The blockchain base assetId | 
  **txHash** | **string**| (Required) The transaction hash | 
 **optional** | ***TxHashApiGetContractAddressByTransactionHashOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TxHashApiGetContractAddressByTransactionHashOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200117**](inline_response_200_117.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetTransactionReceipt**
> InlineResponse200116 GetTransactionReceipt(ctx, baseAssetId, txHash)
Get transaction receipt

Retrieve the transaction receipt by blockchain native asset ID and transaction hash > **Note** > This functionality is exclusively available for EVM (Ethereum Virtual Machine) compatible chains.  </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, and Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **baseAssetId** | **string**| (Required) The blockchain base assetId | 
  **txHash** | **string**| (Required) The transaction hash | 

### Return type

[**InlineResponse200116**](inline_response_200_116.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **SetConfirmationThresholdByTransactionHash**
> InlineResponse20064 SetConfirmationThresholdByTransactionHash(ctx, txHash, optional)
Set confirmation threshold by transaction hash

Overrides the required number of confirmations for transaction completion by transaction hash. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **txHash** | **string**| (Required) The TxHash | 
 **optional** | ***TxHashApiSetConfirmationThresholdByTransactionHashOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TxHashApiSetConfirmationThresholdByTransactionHashOpts struct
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

# **SetConfirmationThresholdByTransactionHash_0**
> InlineResponse20064 SetConfirmationThresholdByTransactionHash_0(ctx, txHash, optional)
Set confirmation threshold by transaction hash

Overrides the required number of confirmations for transaction completion by transaction hash. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **txHash** | **string**| (Required) The TxHash | 
 **optional** | ***TxHashApiSetConfirmationThresholdByTransactionHash_1Opts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TxHashApiSetConfirmationThresholdByTransactionHash_1Opts struct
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


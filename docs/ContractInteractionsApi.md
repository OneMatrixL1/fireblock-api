# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CallAReadFunctionOnADeployedContract**](ContractInteractionsApi.md#CallAReadFunctionOnADeployedContract) | **Post** /contract_interactions/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/functions/read | Call a read function on a deployed contract
[**CallAWriteFunctionOnADeployedContract**](ContractInteractionsApi.md#CallAWriteFunctionOnADeployedContract) | **Post** /contract_interactions/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/functions/write | Call a write function on a deployed contract
[**DecodeAFunctionCallDataErrorOrEventLog**](ContractInteractionsApi.md#DecodeAFunctionCallDataErrorOrEventLog) | **Post** /contract_interactions/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/decode | Decode a function call data, error, or event log
[**GetContractAddressByTransactionHash**](ContractInteractionsApi.md#GetContractAddressByTransactionHash) | **Get** /contract_interactions/base_asset_id/{baseAssetId}/tx_hash/{txHash} | Get contract address by transaction hash
[**GetTransactionReceipt**](ContractInteractionsApi.md#GetTransactionReceipt) | **Get** /contract_interactions/base_asset_id/{baseAssetId}/tx_hash/{txHash}/receipt | Get transaction receipt
[**ReturnDeployedContractSAbi**](ContractInteractionsApi.md#ReturnDeployedContractSAbi) | **Get** /contract_interactions/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/functions | Return deployed contract&#x27;s ABI

# **CallAReadFunctionOnADeployedContract**
> []TokenizationtokensCreateParamsDeployFunctionParams CallAReadFunctionOnADeployedContract(ctx, baseAssetId, contractAddress, optional)
Call a read function on a deployed contract

Call a read function on a deployed contract by blockchain native asset id and contract address

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **baseAssetId** | **string**| (Required)  | 
  **contractAddress** | **string**| (Required) The contract&#x27;s onchain address | 
 **optional** | ***ContractInteractionsApiCallAReadFunctionOnADeployedContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ContractInteractionsApiCallAReadFunctionOnADeployedContractOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **body** | [**optional.Interface of FunctionsReadBody**](FunctionsReadBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**[]TokenizationtokensCreateParamsDeployFunctionParams**](tokenizationtokens_createParams_deployFunctionParams.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **CallAWriteFunctionOnADeployedContract**
> InlineResponse2021 CallAWriteFunctionOnADeployedContract(ctx, baseAssetId, contractAddress, optional)
Call a write function on a deployed contract

Call a write function on a deployed contract by blockchain native asset id and contract address. This creates an onchain transaction, thus it is an async operation. It returns a transaction id that can be polled for status check

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **baseAssetId** | **string**| (Required)  | 
  **contractAddress** | **string**| (Required) The contract&#x27;s onchain address | 
 **optional** | ***ContractInteractionsApiCallAWriteFunctionOnADeployedContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ContractInteractionsApiCallAWriteFunctionOnADeployedContractOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **body** | [**optional.Interface of FunctionsWriteBody**](FunctionsWriteBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2021**](inline_response_202_1.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **DecodeAFunctionCallDataErrorOrEventLog**
> InlineResponse200115 DecodeAFunctionCallDataErrorOrEventLog(ctx, baseAssetId, contractAddress, optional)
Decode a function call data, error, or event log

Decode a function call data, error, or event log from a deployed contract by blockchain native asset id and contract address.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **baseAssetId** | **string**| (Required) The blockchain native asset identifier | 
  **contractAddress** | **string**| (Required) The contract&#x27;s onchain address | 
 **optional** | ***ContractInteractionsApiDecodeAFunctionCallDataErrorOrEventLogOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ContractInteractionsApiDecodeAFunctionCallDataErrorOrEventLogOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **body** | [**optional.Interface of ContractAddressDecodeBody**](ContractAddressDecodeBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200115**](inline_response_200_115.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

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
 **optional** | ***ContractInteractionsApiGetContractAddressByTransactionHashOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ContractInteractionsApiGetContractAddressByTransactionHashOpts struct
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

# **ReturnDeployedContractSAbi**
> InlineResponse200114 ReturnDeployedContractSAbi(ctx, baseAssetId, contractAddress, optional)
Return deployed contract's ABI

Return deployed contract's ABI by blockchain native asset id and contract address. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, and Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **baseAssetId** | **string**| (Required) The blockchain base assetId | 
  **contractAddress** | **string**| (Required) The contract&#x27;s onchain address | 
 **optional** | ***ContractInteractionsApiReturnDeployedContractSAbiOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ContractInteractionsApiReturnDeployedContractSAbiOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse200114**](inline_response_200_114.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


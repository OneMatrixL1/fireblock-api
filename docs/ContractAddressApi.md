# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CallAReadFunctionOnADeployedContract**](ContractAddressApi.md#CallAReadFunctionOnADeployedContract) | **Post** /contract_interactions/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/functions/read | Call a read function on a deployed contract
[**CallAWriteFunctionOnADeployedContract**](ContractAddressApi.md#CallAWriteFunctionOnADeployedContract) | **Post** /contract_interactions/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/functions/write | Call a write function on a deployed contract
[**DecodeAFunctionCallDataErrorOrEventLog**](ContractAddressApi.md#DecodeAFunctionCallDataErrorOrEventLog) | **Post** /contract_interactions/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/decode | Decode a function call data, error, or event log
[**ReturnDeployedContractData**](ContractAddressApi.md#ReturnDeployedContractData) | **Get** /tokenization/contracts/{assetId}/{contractAddress} | Return deployed contract data
[**ReturnDeployedContractSAbi**](ContractAddressApi.md#ReturnDeployedContractSAbi) | **Get** /contract_interactions/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/functions | Return deployed contract&#x27;s ABI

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
 **optional** | ***ContractAddressApiCallAReadFunctionOnADeployedContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ContractAddressApiCallAReadFunctionOnADeployedContractOpts struct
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
 **optional** | ***ContractAddressApiCallAWriteFunctionOnADeployedContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ContractAddressApiCallAWriteFunctionOnADeployedContractOpts struct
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
 **optional** | ***ContractAddressApiDecodeAFunctionCallDataErrorOrEventLogOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ContractAddressApiDecodeAFunctionCallDataErrorOrEventLogOpts struct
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

# **ReturnDeployedContractData**
> InlineResponse20098 ReturnDeployedContractData(ctx, assetId, contractAddress)
Return deployed contract data

Return deployed contract data by blockchain native asset id and contract address

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **assetId** | **string**| (Required)  | 
  **contractAddress** | **string**| (Required) The contract&#x27;s onchain address | 

### Return type

[**InlineResponse20098**](inline_response_200_98.md)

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
 **optional** | ***ContractAddressApiReturnDeployedContractSAbiOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ContractAddressApiReturnDeployedContractSAbiOpts struct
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


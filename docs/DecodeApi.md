# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DecodeAFunctionCallDataErrorOrEventLog**](DecodeApi.md#DecodeAFunctionCallDataErrorOrEventLog) | **Post** /contract_interactions/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/decode | Decode a function call data, error, or event log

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
 **optional** | ***DecodeApiDecodeAFunctionCallDataErrorOrEventLogOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a DecodeApiDecodeAFunctionCallDataErrorOrEventLogOpts struct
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


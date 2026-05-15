# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetSummaryForTheTokenContract**](SummaryApi.md#GetSummaryForTheTokenContract) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/summary | Get summary for the token contract

# **GetSummaryForTheTokenContract**
> InlineResponse200122 GetSummaryForTheTokenContract(ctx, baseAssetId, contractAddress)
Get summary for the token contract

Returns the total number of unique addresses holding balances and the total supply for the specified contract.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **baseAssetId** | **string**| (Required) The blockchain base assetId | 
  **contractAddress** | **string**| (Required) The contract address | 

### Return type

[**InlineResponse200122**](inline_response_200_122.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


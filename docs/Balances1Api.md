# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetLatestBalancesForAllAddressesHoldingTokensFromAContract**](Balances1Api.md#GetLatestBalancesForAllAddressesHoldingTokensFromAContract) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/balances | Get latest balances for all addresses holding tokens from a contract

# **GetLatestBalancesForAllAddressesHoldingTokensFromAContract**
> InlineResponse200123 GetLatestBalancesForAllAddressesHoldingTokensFromAContract(ctx, baseAssetId, contractAddress, optional)
Get latest balances for all addresses holding tokens from a contract

Returns the latest balance for each unique address with support for numeric balance sorting. The `prev` cursor is reserved for future support.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **baseAssetId** | **string**| (Required) The blockchain base assetId | 
  **contractAddress** | **string**| (Required) The contract address | 
 **optional** | ***Balances1ApiGetLatestBalancesForAllAddressesHoldingTokensFromAContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Balances1ApiGetLatestBalancesForAllAddressesHoldingTokensFromAContractOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **accountAddress** | **optional.String**| Optional filter to get balance for a specific account address | 
 **pageCursor** | **optional.String**| Page cursor to get the next page\&quot; | 
 **pageSize** | **optional.String**| Number of items per page (max 100), requesting more then 100 will return 100 items | 
 **sortBy** | **optional.String**| Sorting field for balances | 
 **order** | **optional.String**| ASC / DESC ordering (default DESC) | 

### Return type

[**InlineResponse200123**](inline_response_200_123.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**FetchOnchainTransactionsForAContract**](Transactions12Api.md#FetchOnchainTransactionsForAContract) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/transactions | Fetch onchain transactions for a contract

# **FetchOnchainTransactionsForAContract**
> InlineResponse200119 FetchOnchainTransactionsForAContract(ctx, baseAssetId, contractAddress, optional)
Fetch onchain transactions for a contract

Returns a paginated list of onchain transactions for the specified contract address and base asset ID, optionally filtered by date range.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **baseAssetId** | **string**| (Required) The blockchain base assetId | 
  **contractAddress** | **string**| (Required) The contract address | 
 **optional** | ***Transactions12ApiFetchOnchainTransactionsForAContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Transactions12ApiFetchOnchainTransactionsForAContractOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **startDate** | **optional.String**| Start date of the time range in ISO 8601 format | 
 **endDate** | **optional.String**| End date of the time range in ISO 8601 format | 
 **pageCursor** | **optional.String**| Page cursor to get the next page\&quot; | 
 **pageSize** | **optional.String**| Number of items per page (max 100), requesting more then 100 will return 100 items | 
 **sortBy** | **optional.String**| Sorting field (enum). | 
 **order** | **optional.String**| ASC / DESC ordering (default DESC) | 

### Return type

[**InlineResponse200119**](inline_response_200_119.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


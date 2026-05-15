# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetHistoricalBalanceDataForASpecificAccountInAContract**](AccountAddressApi.md#GetHistoricalBalanceDataForASpecificAccountInAContract) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/account_address/{accountAddress}/balance_history | Get historical balance data for a specific account in a contract
[**GetHistoricalBalanceDataForASpecificAccountInAContract_0**](AccountAddressApi.md#GetHistoricalBalanceDataForASpecificAccountInAContract_0) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/account_address/{accountAddress}/balance_history | Get historical balance data for a specific account in a contract

# **GetHistoricalBalanceDataForASpecificAccountInAContract**
> InlineResponse200121 GetHistoricalBalanceDataForASpecificAccountInAContract(ctx, baseAssetId, contractAddress, accountAddress, optional)
Get historical balance data for a specific account in a contract

Returns the paginated balance history of the specified account in a contract with optional date range and interval filtering.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **baseAssetId** | **string**| (Required) The blockchain base assetId | 
  **contractAddress** | **string**| (Required) The contract address | 
  **accountAddress** | **string**| (Required) The account address to get balance history for | 
 **optional** | ***AccountAddressApiGetHistoricalBalanceDataForASpecificAccountInAContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AccountAddressApiGetHistoricalBalanceDataForASpecificAccountInAContractOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **startDate** | **optional.String**| Start date of the time range in ISO 8601 format | 
 **endDate** | **optional.String**| End date of the time range in ISO 8601 format | 
 **interval** | **optional.String**| Time interval for grouping data | 
 **pageCursor** | **optional.String**| Page cursor to get the next page\&quot; | 
 **pageSize** | **optional.String**| Number of items per page (max 100), requesting more then 100 will return 100 items | 
 **sortBy** | **optional.String**| Sorting field (enum). Sorting only supported by &#x27;blockTimestamp&#x27; | 
 **order** | **optional.String**| ASC / DESC ordering (default DESC) | 

### Return type

[**InlineResponse200121**](inline_response_200_121.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetHistoricalBalanceDataForASpecificAccountInAContract_0**
> InlineResponse200121 GetHistoricalBalanceDataForASpecificAccountInAContract_0(ctx, baseAssetId, contractAddress, accountAddress, optional)
Get historical balance data for a specific account in a contract

Returns the paginated balance history of the specified account in a contract with optional date range and interval filtering.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **baseAssetId** | **string**| (Required) The blockchain base assetId | 
  **contractAddress** | **string**| (Required) The contract address | 
  **accountAddress** | **string**| (Required) The account address to get balance history for | 
 **optional** | ***AccountAddressApiGetHistoricalBalanceDataForASpecificAccountInAContract_1Opts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AccountAddressApiGetHistoricalBalanceDataForASpecificAccountInAContract_1Opts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **startDate** | **optional.String**| Start date of the time range in ISO 8601 format | 
 **endDate** | **optional.String**| End date of the time range in ISO 8601 format | 
 **interval** | **optional.String**| Time interval for grouping data | 
 **pageCursor** | **optional.String**| Page cursor to get the next page\&quot; | 
 **pageSize** | **optional.String**| Number of items per page (max 100), requesting more then 100 will return 100 items | 
 **sortBy** | **optional.String**| Sorting field (enum). Sorting only supported by &#x27;blockTimestamp&#x27; | 
 **order** | **optional.String**| ASC / DESC ordering (default DESC) | 

### Return type

[**InlineResponse200121**](inline_response_200_121.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


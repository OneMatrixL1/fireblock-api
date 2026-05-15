# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**FetchOnchainTransactionsForAContract**](BaseAssetId1Api.md#FetchOnchainTransactionsForAContract) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/transactions | Fetch onchain transactions for a contract
[**FetchOnchainTransactionsForAContract_0**](BaseAssetId1Api.md#FetchOnchainTransactionsForAContract_0) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/transactions | Fetch onchain transactions for a contract
[**GetHistoricalBalanceDataForASpecificAccountInAContract**](BaseAssetId1Api.md#GetHistoricalBalanceDataForASpecificAccountInAContract) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/account_address/{accountAddress}/balance_history | Get historical balance data for a specific account in a contract
[**GetHistoricalBalanceDataForASpecificAccountInAContract_0**](BaseAssetId1Api.md#GetHistoricalBalanceDataForASpecificAccountInAContract_0) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/account_address/{accountAddress}/balance_history | Get historical balance data for a specific account in a contract
[**GetHistoricalTotalSupplyDataForAContract**](BaseAssetId1Api.md#GetHistoricalTotalSupplyDataForAContract) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/total_supply | Get historical total supply data for a contract
[**GetHistoricalTotalSupplyDataForAContract_0**](BaseAssetId1Api.md#GetHistoricalTotalSupplyDataForAContract_0) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/total_supply | Get historical total supply data for a contract
[**GetLatestBalancesForAllAddressesHoldingTokensFromAContract**](BaseAssetId1Api.md#GetLatestBalancesForAllAddressesHoldingTokensFromAContract) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/balances | Get latest balances for all addresses holding tokens from a contract
[**GetLatestBalancesForAllAddressesHoldingTokensFromAContract_0**](BaseAssetId1Api.md#GetLatestBalancesForAllAddressesHoldingTokensFromAContract_0) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/balances | Get latest balances for all addresses holding tokens from a contract
[**GetSummaryForTheTokenContract**](BaseAssetId1Api.md#GetSummaryForTheTokenContract) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/summary | Get summary for the token contract
[**GetSummaryForTheTokenContract_0**](BaseAssetId1Api.md#GetSummaryForTheTokenContract_0) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/summary | Get summary for the token contract
[**GetTheCurrentStateOfAddressesInAnAccessRegistry**](BaseAssetId1Api.md#GetTheCurrentStateOfAddressesInAnAccessRegistry) | **Get** /onchain_data/base_asset_id/{baseAssetId}/access_registry_address/{accessRegistryAddress}/list | Get the current state of addresses in an access registry
[**GetTheCurrentStateOfAddressesInAnAccessRegistry_0**](BaseAssetId1Api.md#GetTheCurrentStateOfAddressesInAnAccessRegistry_0) | **Get** /onchain_data/base_asset_id/{baseAssetId}/access_registry_address/{accessRegistryAddress}/list | Get the current state of addresses in an access registry
[**ListOfActiveRolesForAGivenContractAddressAndBaseAssetId**](BaseAssetId1Api.md#ListOfActiveRolesForAGivenContractAddressAndBaseAssetId) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/roles | List of active roles for a given contract address and base asset ID
[**ListOfActiveRolesForAGivenContractAddressAndBaseAssetId_0**](BaseAssetId1Api.md#ListOfActiveRolesForAGivenContractAddressAndBaseAssetId_0) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/roles | List of active roles for a given contract address and base asset ID
[**SummaryOfAccessRegistryState**](BaseAssetId1Api.md#SummaryOfAccessRegistryState) | **Get** /onchain_data/base_asset_id/{baseAssetId}/access_registry_address/{accessRegistryAddress}/summary | Summary of access registry state
[**SummaryOfAccessRegistryState_0**](BaseAssetId1Api.md#SummaryOfAccessRegistryState_0) | **Get** /onchain_data/base_asset_id/{baseAssetId}/access_registry_address/{accessRegistryAddress}/summary | Summary of access registry state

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
 **optional** | ***BaseAssetId1ApiFetchOnchainTransactionsForAContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a BaseAssetId1ApiFetchOnchainTransactionsForAContractOpts struct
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

# **FetchOnchainTransactionsForAContract_0**
> InlineResponse200119 FetchOnchainTransactionsForAContract_0(ctx, baseAssetId, contractAddress, optional)
Fetch onchain transactions for a contract

Returns a paginated list of onchain transactions for the specified contract address and base asset ID, optionally filtered by date range.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **baseAssetId** | **string**| (Required) The blockchain base assetId | 
  **contractAddress** | **string**| (Required) The contract address | 
 **optional** | ***BaseAssetId1ApiFetchOnchainTransactionsForAContract_1Opts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a BaseAssetId1ApiFetchOnchainTransactionsForAContract_1Opts struct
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
 **optional** | ***BaseAssetId1ApiGetHistoricalBalanceDataForASpecificAccountInAContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a BaseAssetId1ApiGetHistoricalBalanceDataForASpecificAccountInAContractOpts struct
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
 **optional** | ***BaseAssetId1ApiGetHistoricalBalanceDataForASpecificAccountInAContract_2Opts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a BaseAssetId1ApiGetHistoricalBalanceDataForASpecificAccountInAContract_2Opts struct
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

# **GetHistoricalTotalSupplyDataForAContract**
> InlineResponse200120 GetHistoricalTotalSupplyDataForAContract(ctx, baseAssetId, contractAddress, optional)
Get historical total supply data for a contract

Returns the paginated total supply history of the specified contract with optional date range and interval filtering.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **baseAssetId** | **string**| (Required) The blockchain base assetId | 
  **contractAddress** | **string**| (Required) The contract address | 
 **optional** | ***BaseAssetId1ApiGetHistoricalTotalSupplyDataForAContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a BaseAssetId1ApiGetHistoricalTotalSupplyDataForAContractOpts struct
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

[**InlineResponse200120**](inline_response_200_120.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetHistoricalTotalSupplyDataForAContract_0**
> InlineResponse200120 GetHistoricalTotalSupplyDataForAContract_0(ctx, baseAssetId, contractAddress, optional)
Get historical total supply data for a contract

Returns the paginated total supply history of the specified contract with optional date range and interval filtering.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **baseAssetId** | **string**| (Required) The blockchain base assetId | 
  **contractAddress** | **string**| (Required) The contract address | 
 **optional** | ***BaseAssetId1ApiGetHistoricalTotalSupplyDataForAContract_3Opts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a BaseAssetId1ApiGetHistoricalTotalSupplyDataForAContract_3Opts struct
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

[**InlineResponse200120**](inline_response_200_120.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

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
 **optional** | ***BaseAssetId1ApiGetLatestBalancesForAllAddressesHoldingTokensFromAContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a BaseAssetId1ApiGetLatestBalancesForAllAddressesHoldingTokensFromAContractOpts struct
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

# **GetLatestBalancesForAllAddressesHoldingTokensFromAContract_0**
> InlineResponse200123 GetLatestBalancesForAllAddressesHoldingTokensFromAContract_0(ctx, baseAssetId, contractAddress, optional)
Get latest balances for all addresses holding tokens from a contract

Returns the latest balance for each unique address with support for numeric balance sorting. The `prev` cursor is reserved for future support.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **baseAssetId** | **string**| (Required) The blockchain base assetId | 
  **contractAddress** | **string**| (Required) The contract address | 
 **optional** | ***BaseAssetId1ApiGetLatestBalancesForAllAddressesHoldingTokensFromAContract_4Opts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a BaseAssetId1ApiGetLatestBalancesForAllAddressesHoldingTokensFromAContract_4Opts struct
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

# **GetSummaryForTheTokenContract_0**
> InlineResponse200122 GetSummaryForTheTokenContract_0(ctx, baseAssetId, contractAddress)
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

# **GetTheCurrentStateOfAddressesInAnAccessRegistry**
> InlineResponse200124 GetTheCurrentStateOfAddressesInAnAccessRegistry(ctx, baseAssetId, accessRegistryAddress, optional)
Get the current state of addresses in an access registry

Returns the current state of addresses in the specified access registry. Only addresses that are currently active (added but not removed) are included.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **baseAssetId** | **string**| (Required) The blockchain base assetId | 
  **accessRegistryAddress** | **string**| (Required) The access registry address | 
 **optional** | ***BaseAssetId1ApiGetTheCurrentStateOfAddressesInAnAccessRegistryOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a BaseAssetId1ApiGetTheCurrentStateOfAddressesInAnAccessRegistryOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **pageCursor** | **optional.String**| Page cursor to get the next page\&quot; | 
 **pageSize** | **optional.String**| Number of items per page (max 100), requesting more then 100 will return 100 items | 
 **sortBy** | **optional.String**| Sorting field (enum). | 
 **order** | **optional.String**| ASC / DESC ordering (default DESC) | 

### Return type

[**InlineResponse200124**](inline_response_200_124.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetTheCurrentStateOfAddressesInAnAccessRegistry_0**
> InlineResponse200124 GetTheCurrentStateOfAddressesInAnAccessRegistry_0(ctx, baseAssetId, accessRegistryAddress, optional)
Get the current state of addresses in an access registry

Returns the current state of addresses in the specified access registry. Only addresses that are currently active (added but not removed) are included.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **baseAssetId** | **string**| (Required) The blockchain base assetId | 
  **accessRegistryAddress** | **string**| (Required) The access registry address | 
 **optional** | ***BaseAssetId1ApiGetTheCurrentStateOfAddressesInAnAccessRegistry_6Opts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a BaseAssetId1ApiGetTheCurrentStateOfAddressesInAnAccessRegistry_6Opts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **pageCursor** | **optional.String**| Page cursor to get the next page\&quot; | 
 **pageSize** | **optional.String**| Number of items per page (max 100), requesting more then 100 will return 100 items | 
 **sortBy** | **optional.String**| Sorting field (enum). | 
 **order** | **optional.String**| ASC / DESC ordering (default DESC) | 

### Return type

[**InlineResponse200124**](inline_response_200_124.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ListOfActiveRolesForAGivenContractAddressAndBaseAssetId**
> InlineResponse200118 ListOfActiveRolesForAGivenContractAddressAndBaseAssetId(ctx, baseAssetId, contractAddress)
List of active roles for a given contract address and base asset ID

Returns a list of currently active roles for the specified baseAssetId and contractAddress.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **baseAssetId** | **string**| (Required) The blockchain base assetId | 
  **contractAddress** | **string**| (Required) The contract address | 

### Return type

[**InlineResponse200118**](inline_response_200_118.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ListOfActiveRolesForAGivenContractAddressAndBaseAssetId_0**
> InlineResponse200118 ListOfActiveRolesForAGivenContractAddressAndBaseAssetId_0(ctx, baseAssetId, contractAddress)
List of active roles for a given contract address and base asset ID

Returns a list of currently active roles for the specified baseAssetId and contractAddress.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **baseAssetId** | **string**| (Required) The blockchain base assetId | 
  **contractAddress** | **string**| (Required) The contract address | 

### Return type

[**InlineResponse200118**](inline_response_200_118.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **SummaryOfAccessRegistryState**
> InlineResponse200125 SummaryOfAccessRegistryState(ctx, baseAssetId, accessRegistryAddress)
Summary of access registry state

Returns a summary of the current state of the access registry for the specified baseAssetId and accessRegistryAddress.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **baseAssetId** | **string**| (Required) The blockchain base assetId | 
  **accessRegistryAddress** | **string**| (Required) The access registry address | 

### Return type

[**InlineResponse200125**](inline_response_200_125.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **SummaryOfAccessRegistryState_0**
> InlineResponse200125 SummaryOfAccessRegistryState_0(ctx, baseAssetId, accessRegistryAddress)
Summary of access registry state

Returns a summary of the current state of the access registry for the specified baseAssetId and accessRegistryAddress.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **baseAssetId** | **string**| (Required) The blockchain base assetId | 
  **accessRegistryAddress** | **string**| (Required) The access registry address | 

### Return type

[**InlineResponse200125**](inline_response_200_125.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


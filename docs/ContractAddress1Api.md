# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CallAReadFunctionOnADeployedContract**](ContractAddress1Api.md#CallAReadFunctionOnADeployedContract) | **Post** /contract_interactions/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/functions/read | Call a read function on a deployed contract
[**CallAWriteFunctionOnADeployedContract**](ContractAddress1Api.md#CallAWriteFunctionOnADeployedContract) | **Post** /contract_interactions/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/functions/write | Call a write function on a deployed contract
[**DecodeAFunctionCallDataErrorOrEventLog**](ContractAddress1Api.md#DecodeAFunctionCallDataErrorOrEventLog) | **Post** /contract_interactions/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/decode | Decode a function call data, error, or event log
[**FetchOnchainTransactionsForAContract**](ContractAddress1Api.md#FetchOnchainTransactionsForAContract) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/transactions | Fetch onchain transactions for a contract
[**GetHistoricalBalanceDataForASpecificAccountInAContract**](ContractAddress1Api.md#GetHistoricalBalanceDataForASpecificAccountInAContract) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/account_address/{accountAddress}/balance_history | Get historical balance data for a specific account in a contract
[**GetHistoricalTotalSupplyDataForAContract**](ContractAddress1Api.md#GetHistoricalTotalSupplyDataForAContract) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/total_supply | Get historical total supply data for a contract
[**GetLatestBalancesForAllAddressesHoldingTokensFromAContract**](ContractAddress1Api.md#GetLatestBalancesForAllAddressesHoldingTokensFromAContract) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/balances | Get latest balances for all addresses holding tokens from a contract
[**GetSummaryForTheTokenContract**](ContractAddress1Api.md#GetSummaryForTheTokenContract) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/summary | Get summary for the token contract
[**ListOfActiveRolesForAGivenContractAddressAndBaseAssetId**](ContractAddress1Api.md#ListOfActiveRolesForAGivenContractAddressAndBaseAssetId) | **Get** /onchain_data/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/roles | List of active roles for a given contract address and base asset ID
[**ReturnDeployedContractSAbi**](ContractAddress1Api.md#ReturnDeployedContractSAbi) | **Get** /contract_interactions/base_asset_id/{baseAssetId}/contract_address/{contractAddress}/functions | Return deployed contract&#x27;s ABI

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
 **optional** | ***ContractAddress1ApiCallAReadFunctionOnADeployedContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ContractAddress1ApiCallAReadFunctionOnADeployedContractOpts struct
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
 **optional** | ***ContractAddress1ApiCallAWriteFunctionOnADeployedContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ContractAddress1ApiCallAWriteFunctionOnADeployedContractOpts struct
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
 **optional** | ***ContractAddress1ApiDecodeAFunctionCallDataErrorOrEventLogOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ContractAddress1ApiDecodeAFunctionCallDataErrorOrEventLogOpts struct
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
 **optional** | ***ContractAddress1ApiFetchOnchainTransactionsForAContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ContractAddress1ApiFetchOnchainTransactionsForAContractOpts struct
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
 **optional** | ***ContractAddress1ApiGetHistoricalBalanceDataForASpecificAccountInAContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ContractAddress1ApiGetHistoricalBalanceDataForASpecificAccountInAContractOpts struct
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
 **optional** | ***ContractAddress1ApiGetHistoricalTotalSupplyDataForAContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ContractAddress1ApiGetHistoricalTotalSupplyDataForAContractOpts struct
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
 **optional** | ***ContractAddress1ApiGetLatestBalancesForAllAddressesHoldingTokensFromAContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ContractAddress1ApiGetLatestBalancesForAllAddressesHoldingTokensFromAContractOpts struct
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
 **optional** | ***ContractAddress1ApiReturnDeployedContractSAbiOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ContractAddress1ApiReturnDeployedContractSAbiOpts struct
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


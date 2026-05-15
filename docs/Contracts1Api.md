# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**FetchTheContractAbi**](Contracts1Api.md#FetchTheContractAbi) | **Post** /tokenization/contracts/fetch_abi | Fetch the contract ABI
[**ListDeployedContractsData**](Contracts1Api.md#ListDeployedContractsData) | **Get** /tokenization/contracts | List deployed contracts data
[**ReturnDeployedContractData**](Contracts1Api.md#ReturnDeployedContractData) | **Get** /tokenization/contracts/{assetId}/{contractAddress} | Return deployed contract data
[**ReturnDeployedContractDataById**](Contracts1Api.md#ReturnDeployedContractDataById) | **Get** /tokenization/contracts/{id} | Return deployed contract data by id
[**SaveContractAbi**](Contracts1Api.md#SaveContractAbi) | **Post** /tokenization/contracts/abi | Save contract ABI

# **FetchTheContractAbi**
> InlineResponse20099 FetchTheContractAbi(ctx, optional)
Fetch the contract ABI

Fetch the ABI. If not found fetch the ABI from the block explorer

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***Contracts1ApiFetchTheContractAbiOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Contracts1ApiFetchTheContractAbiOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of ContractsFetchAbiBody**](ContractsFetchAbiBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20099**](inline_response_200_99.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ListDeployedContractsData**
> InlineResponse200100 ListDeployedContractsData(ctx, optional)
List deployed contracts data

Return a filtered lean representation of the deployed contracts data on all blockchains (paginated)

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***Contracts1ApiListDeployedContractsDataOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Contracts1ApiListDeployedContractsDataOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pageCursor** | **optional.String**| Page cursor to get the next page | 
 **pageSize** | **optional.String**| Number of items per page, requesting more then max will return max items | 
 **contractAddress** | **optional.String**| The contract&#x27;s onchain address | 
 **baseAssetId** | **optional.String**|  | 
 **contractTemplateId** | **optional.String**|  | 

### Return type

[**InlineResponse200100**](inline_response_200_100.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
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

# **ReturnDeployedContractDataById**
> InlineResponse20098 ReturnDeployedContractDataById(ctx, id)
Return deployed contract data by id

Return deployed contract data by id

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **id** | **string**| (Required) The deployed contract data identifier | 

### Return type

[**InlineResponse20098**](inline_response_200_98.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **SaveContractAbi**
> InlineResponse20099 SaveContractAbi(ctx, optional)
Save contract ABI

Save contract ABI for the tenant

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***Contracts1ApiSaveContractAbiOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Contracts1ApiSaveContractAbiOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of ContractsAbiBody**](ContractsAbiBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20099**](inline_response_200_99.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetTheCurrentStateOfAddressesInAnAccessRegistry**](AccessRegistryAddressApi.md#GetTheCurrentStateOfAddressesInAnAccessRegistry) | **Get** /onchain_data/base_asset_id/{baseAssetId}/access_registry_address/{accessRegistryAddress}/list | Get the current state of addresses in an access registry
[**GetTheCurrentStateOfAddressesInAnAccessRegistry_0**](AccessRegistryAddressApi.md#GetTheCurrentStateOfAddressesInAnAccessRegistry_0) | **Get** /onchain_data/base_asset_id/{baseAssetId}/access_registry_address/{accessRegistryAddress}/list | Get the current state of addresses in an access registry
[**SummaryOfAccessRegistryState**](AccessRegistryAddressApi.md#SummaryOfAccessRegistryState) | **Get** /onchain_data/base_asset_id/{baseAssetId}/access_registry_address/{accessRegistryAddress}/summary | Summary of access registry state
[**SummaryOfAccessRegistryState_0**](AccessRegistryAddressApi.md#SummaryOfAccessRegistryState_0) | **Get** /onchain_data/base_asset_id/{baseAssetId}/access_registry_address/{accessRegistryAddress}/summary | Summary of access registry state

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
 **optional** | ***AccessRegistryAddressApiGetTheCurrentStateOfAddressesInAnAccessRegistryOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AccessRegistryAddressApiGetTheCurrentStateOfAddressesInAnAccessRegistryOpts struct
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
 **optional** | ***AccessRegistryAddressApiGetTheCurrentStateOfAddressesInAnAccessRegistry_1Opts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AccessRegistryAddressApiGetTheCurrentStateOfAddressesInAnAccessRegistry_1Opts struct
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


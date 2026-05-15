# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetABlockchainById**](BlockchainsApi.md#GetABlockchainById) | **Get** /blockchains/{id} | Get a Blockchain by ID
[**ListBlockchains**](BlockchainsApi.md#ListBlockchains) | **Get** /blockchains | List blockchains

# **GetABlockchainById**
> InlineResponse20061 GetABlockchainById(ctx, id)
Get a Blockchain by ID

Returns a blockchain by ID or legacyID. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **id** | **string**| (Required) The ID or legacyId of the blockchain | 

### Return type

[**InlineResponse20061**](inline_response_200_61.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ListBlockchains**
> InlineResponse20062 ListBlockchains(ctx, optional)
List blockchains

Returns all blockchains supported by Fireblocks.</br> 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***BlockchainsApiListBlockchainsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a BlockchainsApiListBlockchainsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **protocol** | **optional.String**| Blockchain protocol | 
 **deprecated** | **optional.String**| Is blockchain deprecated | 
 **test** | **optional.String**| Is test blockchain | 
 **ids** | **optional.String**| A list of blockchain IDs (max 100) | 
 **pageCursor** | **optional.String**| Page cursor to fetch | 
 **pageSize** | **optional.String**| Items per page (max 500) | 

### Return type

[**InlineResponse20062**](inline_response_200_62.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


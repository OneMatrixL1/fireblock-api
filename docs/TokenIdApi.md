# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetCollectionTokenDetails**](TokenIdApi.md#GetCollectionTokenDetails) | **Get** /tokenization/collections/{id}/tokens/{tokenId} | Get collection token details

# **GetCollectionTokenDetails**
> InlineResponse200112 GetCollectionTokenDetails(ctx, id, tokenId)
Get collection token details

Get collection token details by id

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **id** | **string**| (Required) The collection link id | 
  **tokenId** | **string**| (Required) The tokenId as it appears on the blockchain | 

### Return type

[**InlineResponse200112**](inline_response_200_112.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


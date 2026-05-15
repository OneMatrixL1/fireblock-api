# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetABlockchainById**](Id12Api.md#GetABlockchainById) | **Get** /blockchains/{id} | Get a Blockchain by ID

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


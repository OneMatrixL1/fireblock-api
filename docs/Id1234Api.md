# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ReturnDeployedContractDataById**](Id1234Api.md#ReturnDeployedContractDataById) | **Get** /tokenization/contracts/{id} | Return deployed contract data by id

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


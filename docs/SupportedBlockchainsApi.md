# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetSupportedBlockchainsForTheTemplate**](SupportedBlockchainsApi.md#GetSupportedBlockchainsForTheTemplate) | **Get** /tokenization/templates/{contractTemplateId}/supported_blockchains | Get supported blockchains for the template

# **GetSupportedBlockchainsForTheTemplate**
> InlineResponse20095 GetSupportedBlockchainsForTheTemplate(ctx, contractTemplateId)
Get supported blockchains for the template

Get supported blockchains for the template

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **contractTemplateId** | **string**| (Required) The Contract Template identifier | 

### Return type

[**InlineResponse20095**](inline_response_200_95.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


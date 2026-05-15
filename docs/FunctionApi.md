# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ReturnContractTemplateSFunction**](FunctionApi.md#ReturnContractTemplateSFunction) | **Get** /tokenization/templates/{contractTemplateId}/function | Return contract template&#x27;s function

# **ReturnContractTemplateSFunction**
> InlineResponse20094 ReturnContractTemplateSFunction(ctx, contractTemplateId, optional)
Return contract template's function

Return contract template`s function ABI by signature

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **contractTemplateId** | **string**| (Required) The Contract Template identifier | 
 **optional** | ***FunctionApiReturnContractTemplateSFunctionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a FunctionApiReturnContractTemplateSFunctionOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **functionSignature** | **optional.String**| (Required)  | 

### Return type

[**InlineResponse20094**](inline_response_200_94.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ReturnContractTemplateSConstructor**](ConstructorApi.md#ReturnContractTemplateSConstructor) | **Get** /tokenization/templates/{contractTemplateId}/constructor | Return contract template&#x27;s constructor

# **ReturnContractTemplateSConstructor**
> InlineResponse20094 ReturnContractTemplateSConstructor(ctx, contractTemplateId, optional)
Return contract template's constructor

Return contract template's constructor ABI

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **contractTemplateId** | **string**| (Required) The Contract Template identifier | 
 **optional** | ***ConstructorApiReturnContractTemplateSConstructorOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ConstructorApiReturnContractTemplateSConstructorOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **withDocs** | **optional.String**| true if you want to get the abi with its docs | 

### Return type

[**InlineResponse20094**](inline_response_200_94.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


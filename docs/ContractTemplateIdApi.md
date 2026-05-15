# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DeleteAContractTemplateById**](ContractTemplateIdApi.md#DeleteAContractTemplateById) | **Delete** /tokenization/templates/{contractTemplateId} | Delete a contract template by id
[**DeployContract**](ContractTemplateIdApi.md#DeployContract) | **Post** /tokenization/templates/{contractTemplateId}/deploy | Deploy contract
[**GetSupportedBlockchainsForTheTemplate**](ContractTemplateIdApi.md#GetSupportedBlockchainsForTheTemplate) | **Get** /tokenization/templates/{contractTemplateId}/supported_blockchains | Get supported blockchains for the template
[**ReturnContractTemplateById**](ContractTemplateIdApi.md#ReturnContractTemplateById) | **Get** /tokenization/templates/{contractTemplateId} | Return contract template by id
[**ReturnContractTemplateSConstructor**](ContractTemplateIdApi.md#ReturnContractTemplateSConstructor) | **Get** /tokenization/templates/{contractTemplateId}/constructor | Return contract template&#x27;s constructor
[**ReturnContractTemplateSFunction**](ContractTemplateIdApi.md#ReturnContractTemplateSFunction) | **Get** /tokenization/templates/{contractTemplateId}/function | Return contract template&#x27;s function

# **DeleteAContractTemplateById**
> DeleteAContractTemplateById(ctx, contractTemplateId)
Delete a contract template by id

Delete a contract by id. allowed only for private contract templates. Notice: it is irreversible!

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **contractTemplateId** | **string**| (Required) The Contract Template identifier | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **DeployContract**
> InlineResponse2021 DeployContract(ctx, contractTemplateId, optional)
Deploy contract

Deploy a new contract by contract template id. If you wish to deploy a token (ERC20, ERC721 etc), and create asset please use POST /tokenization

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **contractTemplateId** | **string**| (Required) The Contract Template identifier | 
 **optional** | ***ContractTemplateIdApiDeployContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ContractTemplateIdApiDeployContractOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of ContractTemplateIdDeployBody**](ContractTemplateIdDeployBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2021**](inline_response_202_1.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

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

# **ReturnContractTemplateById**
> InlineResponse20096 ReturnContractTemplateById(ctx, contractTemplateId)
Return contract template by id

Return detailed information about the contract template

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **contractTemplateId** | **string**| (Required) The Contract Template identifier | 

### Return type

[**InlineResponse20096**](inline_response_200_96.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ReturnContractTemplateSConstructor**
> InlineResponse20094 ReturnContractTemplateSConstructor(ctx, contractTemplateId, optional)
Return contract template's constructor

Return contract template's constructor ABI

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **contractTemplateId** | **string**| (Required) The Contract Template identifier | 
 **optional** | ***ContractTemplateIdApiReturnContractTemplateSConstructorOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ContractTemplateIdApiReturnContractTemplateSConstructorOpts struct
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

# **ReturnContractTemplateSFunction**
> InlineResponse20094 ReturnContractTemplateSFunction(ctx, contractTemplateId, optional)
Return contract template's function

Return contract template`s function ABI by signature

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **contractTemplateId** | **string**| (Required) The Contract Template identifier | 
 **optional** | ***ContractTemplateIdApiReturnContractTemplateSFunctionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ContractTemplateIdApiReturnContractTemplateSFunctionOpts struct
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


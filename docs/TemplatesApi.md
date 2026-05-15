# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DeleteAContractTemplateById**](TemplatesApi.md#DeleteAContractTemplateById) | **Delete** /tokenization/templates/{contractTemplateId} | Delete a contract template by id
[**DeployContract**](TemplatesApi.md#DeployContract) | **Post** /tokenization/templates/{contractTemplateId}/deploy | Deploy contract
[**GetSupportedBlockchainsForTheTemplate**](TemplatesApi.md#GetSupportedBlockchainsForTheTemplate) | **Get** /tokenization/templates/{contractTemplateId}/supported_blockchains | Get supported blockchains for the template
[**ListAllContractTemplates**](TemplatesApi.md#ListAllContractTemplates) | **Get** /tokenization/templates | List all contract templates
[**ReturnContractTemplateById**](TemplatesApi.md#ReturnContractTemplateById) | **Get** /tokenization/templates/{contractTemplateId} | Return contract template by id
[**ReturnContractTemplateSConstructor**](TemplatesApi.md#ReturnContractTemplateSConstructor) | **Get** /tokenization/templates/{contractTemplateId}/constructor | Return contract template&#x27;s constructor
[**ReturnContractTemplateSFunction**](TemplatesApi.md#ReturnContractTemplateSFunction) | **Get** /tokenization/templates/{contractTemplateId}/function | Return contract template&#x27;s function
[**UploadContractTemplate**](TemplatesApi.md#UploadContractTemplate) | **Post** /tokenization/templates | Upload contract template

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
 **optional** | ***TemplatesApiDeployContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TemplatesApiDeployContractOpts struct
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

# **ListAllContractTemplates**
> InlineResponse20097 ListAllContractTemplates(ctx, optional)
List all contract templates

Return minimal representation of all the contract templates available for the workspace. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***TemplatesApiListAllContractTemplatesOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TemplatesApiListAllContractTemplatesOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **optional.String**| Items per page (max 100) | 
 **offset** | **optional.String**| Paging offset | 
 **pageCursor** | **optional.String**| Page cursor to get the next page | 
 **pageSize** | **optional.String**| Number of items per page, requesting more then max will return max items | 
 **type_** | **optional.String**| The type of the contract templates you wish to retrieve. Can accept one type, more or none | 
 **initializationPhase** | **optional.String**| For standalone contracts use ON_DEPLOYMENT and for contracts that are behind proxies use POST_DEPLOYMENT | 

### Return type

[**InlineResponse20097**](inline_response_200_97.md)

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
 **optional** | ***TemplatesApiReturnContractTemplateSConstructorOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TemplatesApiReturnContractTemplateSConstructorOpts struct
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
 **optional** | ***TemplatesApiReturnContractTemplateSFunctionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TemplatesApiReturnContractTemplateSFunctionOpts struct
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

# **UploadContractTemplate**
> InlineResponse20096 UploadContractTemplate(ctx, optional)
Upload contract template

Upload a new contract template. This contract template will be available for the workspace

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***TemplatesApiUploadContractTemplateOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a TemplatesApiUploadContractTemplateOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of TokenizationTemplatesBody**](TokenizationTemplatesBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20096**](inline_response_200_96.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


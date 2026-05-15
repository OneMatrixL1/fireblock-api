# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AddAContract**](ContractsApi.md#AddAContract) | **Post** /contracts | Add a contract
[**AddAnAssetToAWhitelistedContract**](ContractsApi.md#AddAnAssetToAWhitelistedContract) | **Post** /contracts/{contractId}/{assetId} | Add an asset to a whitelisted contract
[**DeleteAContract**](ContractsApi.md#DeleteAContract) | **Delete** /contracts/{contractId} | Delete a contract
[**DeleteAnAssetFromAWhitelistedContract**](ContractsApi.md#DeleteAnAssetFromAWhitelistedContract) | **Delete** /contracts/{contractId}/{assetId} | Delete an asset from a whitelisted contract
[**FindASpecificWhitelistedContract**](ContractsApi.md#FindASpecificWhitelistedContract) | **Get** /contracts/{contractId} | Find a Specific Whitelisted Contract
[**FindAWhitelistedContractSAsset**](ContractsApi.md#FindAWhitelistedContractSAsset) | **Get** /contracts/{contractId}/{assetId} | Find a whitelisted contract&#x27;s asset
[**ListWhitelistedContracts**](ContractsApi.md#ListWhitelistedContracts) | **Get** /contracts | List Whitelisted Contracts

# **AddAContract**
> InlineResponse20048 AddAContract(ctx, optional)
Add a contract

Adds a contract to the workspace whitelist. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***ContractsApiAddAContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ContractsApiAddAContractOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of ContractsBody**](ContractsBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20048**](inline_response_200_48.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **AddAnAssetToAWhitelistedContract**
> InlineResponse20055 AddAnAssetToAWhitelistedContract(ctx, contractId, assetId, optional)
Add an asset to a whitelisted contract

Adds an asset to a whitelisted contract. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **contractId** | **string**| (Required) The ID of the contract | 
  **assetId** | **string**| (Required) The ID of the asset to delete | 
 **optional** | ***ContractsApiAddAnAssetToAWhitelistedContractOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ContractsApiAddAnAssetToAWhitelistedContractOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **body** | [**optional.Interface of ContractIdAssetIdBody**](ContractIdAssetIdBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20055**](inline_response_200_55.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **DeleteAContract**
> DeleteAContract(ctx, contractId)
Delete a contract

Deletes a contract by ID. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **contractId** | **string**| (Required) The ID of the contract to delete | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **DeleteAnAssetFromAWhitelistedContract**
> DeleteAnAssetFromAWhitelistedContract(ctx, contractId, assetId)
Delete an asset from a whitelisted contract

Deletes a whitelisted contract asset by ID. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **contractId** | **string**| (Required) The ID of the contract | 
  **assetId** | **string**| (Required) The ID of the asset to delete | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **FindASpecificWhitelistedContract**
> InlineResponse20048 FindASpecificWhitelistedContract(ctx, contractId)
Find a Specific Whitelisted Contract

Returns a whitelisted contract by Fireblocks Contract ID. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **contractId** | **string**| (Required) The ID of the contract to delete | 

### Return type

[**InlineResponse20048**](inline_response_200_48.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **FindAWhitelistedContractSAsset**
> InlineResponse20055 FindAWhitelistedContractSAsset(ctx, contractId, assetId)
Find a whitelisted contract's asset

Returns a whitelisted contract's asset by ID. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **contractId** | **string**| (Required) The ID of the contract | 
  **assetId** | **string**| (Required) The ID of the asset to delete | 

### Return type

[**InlineResponse20055**](inline_response_200_55.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ListWhitelistedContracts**
> []InlineResponse20049 ListWhitelistedContracts(ctx, )
List Whitelisted Contracts

Gets a list of whitelisted contracts. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**[]InlineResponse20049**](inline_response_200_49.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetVaultAccountsPaginated**](AccountsPagedApi.md#GetVaultAccountsPaginated) | **Get** /vault/accounts_paged | Get vault accounts (Paginated)

# **GetVaultAccountsPaginated**
> InlineResponse20015 GetVaultAccountsPaginated(ctx, optional)
Get vault accounts (Paginated)

Gets all vault accounts in your workspace. This endpoint returns a limited amount of results with a quick response time. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***AccountsPagedApiGetVaultAccountsPaginatedOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AccountsPagedApiGetVaultAccountsPaginatedOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **namePrefix** | **optional.String**|  | 
 **nameSuffix** | **optional.String**|  | 
 **minAmountThreshold** | **optional.String**| Specifying minAmountThreshold will filter accounts whose total balance is greater than this value; otherwise, it returns all accounts. The amount set in this parameter represents the native asset amount, not its USD value. | 
 **assetId** | **optional.String**|  | 
 **orderBy** | **optional.String**|  | 
 **before** | **optional.String**|  | 
 **after** | **optional.String**|  | 
 **limit** | **optional.String**|  | 
 **tagIds** | **optional.String**| DEPRECATED - use includeTagIds instead | 
 **includeTagIds** | **optional.String**| List of tag IDs to include. Vault accounts with any of these tags will be included | 
 **excludeTagIds** | **optional.String**| List of tag IDs to exclude. Vault accounts with any of these tags will be filtered out | 

### Return type

[**InlineResponse20015**](inline_response_200_15.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


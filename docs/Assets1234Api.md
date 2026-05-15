# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ListAllDistinctOwnedTokensPaginated**](Assets1234Api.md#ListAllDistinctOwnedTokensPaginated) | **Get** /nfts/ownership/assets | List all distinct owned tokens (paginated)

# **ListAllDistinctOwnedTokensPaginated**
> InlineResponse200136 ListAllDistinctOwnedTokensPaginated(ctx, optional)
List all distinct owned tokens (paginated)

Returns all owned distinct tokens (for your tenant) and their data in your workspace. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***Assets1234ApiListAllDistinctOwnedTokensPaginatedOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Assets1234ApiListAllDistinctOwnedTokensPaginatedOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ncwId** | **optional.String**| Tenant&#x27;s Non-Custodial Wallet ID | 
 **walletType** | **optional.String**| Wallet type, it can be &#x60;VAULT_ACCOUNT&#x60; or &#x60;END_USER_WALLET&#x60; | 
 **pageCursor** | **optional.String**| Page cursor to fetch | 
 **pageSize** | **optional.String**| Items per page (max 100) | 
 **sort** | **optional.String**| Sort by param, it can be one param or a list of params separated by comma | 
 **order** | **optional.String**| Order direction, it can be &#x60;ASC&#x60; for ascending or &#x60;DESC&#x60; for descending | 
 **status** | **optional.String**| Token ownership status | 
 **search** | **optional.String**| Search owned tokens by token name | 
 **spam** | **optional.String**| Token ownership spam status. | 

### Return type

[**InlineResponse200136**](inline_response_200_136.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


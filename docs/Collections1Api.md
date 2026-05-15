# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ListOwnedCollectionsPaginated**](Collections1Api.md#ListOwnedCollectionsPaginated) | **Get** /nfts/ownership/collections | List owned collections (paginated)

# **ListOwnedCollectionsPaginated**
> InlineResponse200137 ListOwnedCollectionsPaginated(ctx, optional)
List owned collections (paginated)

Returns all collections in your workspace 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***Collections1ApiListOwnedCollectionsPaginatedOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Collections1ApiListOwnedCollectionsPaginatedOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ncwId** | **optional.String**| Tenant&#x27;s Non-Custodial Wallet ID | 
 **walletType** | **optional.String**| Wallet type, it can be &#x60;VAULT_ACCOUNT&#x60; or &#x60;END_USER_WALLET&#x60; | 
 **search** | **optional.String**| Search owned collections. Possible criteria for search: collection name, collection contract address. | 
 **pageCursor** | **optional.String**| Page cursor to fetch | 
 **pageSize** | **optional.String**| Items per page (max 100) | 
 **sort** | **optional.String**| Sort by param, it can be one param or a list of params separated by comma | 
 **order** | **optional.String**| Order direction, it can be &#x60;ASC&#x60; for ascending or &#x60;DESC&#x60; for descending | 
 **status** | **optional.String**| Token ownership status | 

### Return type

[**InlineResponse200137**](inline_response_200_137.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


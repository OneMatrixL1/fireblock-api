# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ListTokenDataById**](Tokens1234Api.md#ListTokenDataById) | **Get** /nfts/tokens/{id} | List token data by ID
[**ListTokensByIds**](Tokens1234Api.md#ListTokensByIds) | **Get** /nfts/tokens | List tokens by IDs
[**RefreshTokenMetadata**](Tokens1234Api.md#RefreshTokenMetadata) | **Put** /nfts/tokens/{id} | Refresh token metadata

# **ListTokenDataById**
> InlineResponse200138 ListTokenDataById(ctx, id)
List token data by ID

Returns the requested token data. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **id** | **string**| (Required) NFT ID | 

### Return type

[**InlineResponse200138**](inline_response_200_138.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ListTokensByIds**
> InlineResponse200136 ListTokensByIds(ctx, optional)
List tokens by IDs

Returns the requested tokens data. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***Tokens1234ApiListTokensByIdsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Tokens1234ApiListTokensByIdsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ids** | **optional.String**| (Required) A comma separated list of NFT IDs. Up to 100 are allowed in a single request. | 
 **pageCursor** | **optional.String**| Page cursor to fetch | 
 **pageSize** | **optional.String**| Items per page (max 100) | 
 **sort** | **optional.String**| Sort by param, it can be one param or a list of params separated by comma | 
 **order** | **optional.String**| Order direction, it can be &#x60;ASC&#x60; for ascending or &#x60;DESC&#x60; for descending | 

### Return type

[**InlineResponse200136**](inline_response_200_136.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **RefreshTokenMetadata**
> RefreshTokenMetadata(ctx, id, optional)
Refresh token metadata

Updates the latest token metadata. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **id** | **string**| (Required) NFT ID | 
 **optional** | ***Tokens1234ApiRefreshTokenMetadataOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Tokens1234ApiRefreshTokenMetadataOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xEndUserWalletId** | **optional.String**| Unique ID of the End-User wallet to the API request. Required for end-user wallet operations. | 
 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


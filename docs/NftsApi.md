# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ListAllDistinctOwnedTokensPaginated**](NftsApi.md#ListAllDistinctOwnedTokensPaginated) | **Get** /nfts/ownership/assets | List all distinct owned tokens (paginated)
[**ListAllOwnedTokensPaginated**](NftsApi.md#ListAllOwnedTokensPaginated) | **Get** /nfts/ownership/tokens | List all owned tokens (paginated)
[**ListOwnedCollectionsPaginated**](NftsApi.md#ListOwnedCollectionsPaginated) | **Get** /nfts/ownership/collections | List owned collections (paginated)
[**ListTokenDataById**](NftsApi.md#ListTokenDataById) | **Get** /nfts/tokens/{id} | List token data by ID
[**ListTokensByIds**](NftsApi.md#ListTokensByIds) | **Get** /nfts/tokens | List tokens by IDs
[**RefreshTokenMetadata**](NftsApi.md#RefreshTokenMetadata) | **Put** /nfts/tokens/{id} | Refresh token metadata
[**RefreshVaultAccountTokens**](NftsApi.md#RefreshVaultAccountTokens) | **Put** /nfts/ownership/tokens | Refresh vault account tokens
[**UpdateTokenOwnershipStatus**](NftsApi.md#UpdateTokenOwnershipStatus) | **Put** /nfts/ownership/tokens/{id}/status | Update token ownership status
[**UpdateTokensOwnershipSpamProperty**](NftsApi.md#UpdateTokensOwnershipSpamProperty) | **Put** /nfts/ownership/tokens/spam | Update tokens ownership spam property
[**UpdateTokensOwnershipStatus**](NftsApi.md#UpdateTokensOwnershipStatus) | **Put** /nfts/ownership/tokens/status | Update tokens ownership status

# **ListAllDistinctOwnedTokensPaginated**
> InlineResponse200136 ListAllDistinctOwnedTokensPaginated(ctx, optional)
List all distinct owned tokens (paginated)

Returns all owned distinct tokens (for your tenant) and their data in your workspace. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***NftsApiListAllDistinctOwnedTokensPaginatedOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NftsApiListAllDistinctOwnedTokensPaginatedOpts struct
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

# **ListAllOwnedTokensPaginated**
> InlineResponse200135 ListAllOwnedTokensPaginated(ctx, optional)
List all owned tokens (paginated)

Returns all tokens and their data in your workspace. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***NftsApiListAllOwnedTokensPaginatedOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NftsApiListAllOwnedTokensPaginatedOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **blockchainDescriptor** | **optional.String**| Blockchain descriptor filter | 
 **vaultAccountIds** | **optional.String**| A comma separated list of Vault Account IDs. Up to 100 are allowed in a single request.  This field will be ignored when walletType&#x3D;END_USER_WALLET or ncwId is provided. | 
 **ncwId** | **optional.String**| Tenant&#x27;s Non-Custodial Wallet ID | 
 **ncwAccountIds** | **optional.String**| A comma separated list of Non-Custodial account IDs. Up to 100 are allowed in a single request. This field will be ignored when walletType&#x3D;VAULT_ACCOUNT or ncwId is not provided. | 
 **walletType** | **optional.String**| Wallet type, it can be &#x60;VAULT_ACCOUNT&#x60; or &#x60;END_USER_WALLET&#x60; | 
 **ids** | **optional.String**| A comma separated list of NFT IDs. Up to 100 are allowed in a single request. | 
 **collectionIds** | **optional.String**| A comma separated list of collection IDs. Up to 100 are allowed in a single request. | 
 **pageCursor** | **optional.String**| Page cursor to fetch | 
 **pageSize** | **optional.String**| Items per page (max 100) | 
 **sort** | **optional.String**| Sort by param, it can be one param or a list of params separated by comma | 
 **order** | **optional.String**| Order direction, it can be &#x60;ASC&#x60; for ascending or &#x60;DESC&#x60; for descending | 
 **status** | **optional.String**| Token ownership status | 
 **search** | **optional.String**| Search owned tokens and their collections. Possible criteria for search:  token name and id within the contract/collection, collection name, blockchain descriptor and name. | 
 **spam** | **optional.String**| Token ownership spam status. | 

### Return type

[**InlineResponse200135**](inline_response_200_135.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ListOwnedCollectionsPaginated**
> InlineResponse200137 ListOwnedCollectionsPaginated(ctx, optional)
List owned collections (paginated)

Returns all collections in your workspace 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***NftsApiListOwnedCollectionsPaginatedOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NftsApiListOwnedCollectionsPaginatedOpts struct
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
 **optional** | ***NftsApiListTokensByIdsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NftsApiListTokensByIdsOpts struct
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
 **optional** | ***NftsApiRefreshTokenMetadataOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NftsApiRefreshTokenMetadataOpts struct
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

# **RefreshVaultAccountTokens**
> RefreshVaultAccountTokens(ctx, optional)
Refresh vault account tokens

Updates all tokens and balances per blockchain and vault account. Learn more about Fireblocks NFT management in the following [guide](https://developers.fireblocks.com/reference/deploy-an-nft-collection).  </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***NftsApiRefreshVaultAccountTokensOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NftsApiRefreshVaultAccountTokensOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **blockchainDescriptor** | **optional.String**| (Required) Blockchain descriptor filter | 
 **vaultAccountId** | **optional.String**| (Required) Vault account filter | 
 **idempotencyKey** | **optional.String**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **UpdateTokenOwnershipStatus**
> UpdateTokenOwnershipStatus(ctx, id, optional)
Update token ownership status

Updates token status for a tenant, in all tenant vaults. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **id** | **string**| (Required) NFT ID | 
 **optional** | ***NftsApiUpdateTokenOwnershipStatusOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NftsApiUpdateTokenOwnershipStatusOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of IdStatusBody**](IdStatusBody.md)|  | 
 **xEndUserWalletId** | **optional.**| Unique ID of the End-User wallet to the API request. Required for end-user wallet operations. | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **UpdateTokensOwnershipSpamProperty**
> UpdateTokensOwnershipSpamProperty(ctx, optional)
Update tokens ownership spam property

Updates tokens spam property for a tenant's token ownerships, in all tenant vaults.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***NftsApiUpdateTokensOwnershipSpamPropertyOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NftsApiUpdateTokensOwnershipSpamPropertyOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of []TokensSpamBody**](tokens_spam_body.md)|  | 
 **xEndUserWalletId** | **optional.**| Unique ID of the End-User wallet to the API request. Required for end-user wallet operations. | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **UpdateTokensOwnershipStatus**
> UpdateTokensOwnershipStatus(ctx, optional)
Update tokens ownership status

Updates tokens status for a tenant, in all tenant vaults.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***NftsApiUpdateTokensOwnershipStatusOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a NftsApiUpdateTokensOwnershipStatusOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of []TokensStatusBody**](tokens_status_body.md)|  | 
 **xEndUserWalletId** | **optional.**| Unique ID of the End-User wallet to the API request. Required for end-user wallet operations. | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


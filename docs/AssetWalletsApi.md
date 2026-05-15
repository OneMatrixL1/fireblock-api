# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetVaultWalletsPaginated**](AssetWalletsApi.md#GetVaultWalletsPaginated) | **Get** /vault/asset_wallets | Get vault wallets (Paginated)

# **GetVaultWalletsPaginated**
> InlineResponse20016 GetVaultWalletsPaginated(ctx, optional)
Get vault wallets (Paginated)

Get all vault wallets of the vault accounts in your workspace.  A vault wallet is an asset in a vault account.   This method allows fast traversal of all account balances. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***AssetWalletsApiGetVaultWalletsPaginatedOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AssetWalletsApiGetVaultWalletsPaginatedOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **totalAmountLargerThan** | **optional.String**| When specified, only vault wallets with total balance greater than this amount are returned. | 
 **assetId** | **optional.String**| When specified, only vault wallets with the specified ID are returned. | 
 **orderBy** | **optional.String**|  | 
 **before** | **optional.String**| Fetches the next paginated response before this element.  This element is a cursor and is returned at the response of the previous page.  | 
 **after** | **optional.String**| Fetches the next paginated response after this element. This element is a cursor and is returned at the response of the previous page. | 
 **limit** | **optional.String**| The maximum number of vault wallets in a single response.   The default is 200 and the maximum is 1000.  | 

### Return type

[**InlineResponse20016**](inline_response_200_16.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


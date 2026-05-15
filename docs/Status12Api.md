# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**UpdateTokenOwnershipStatus**](Status12Api.md#UpdateTokenOwnershipStatus) | **Put** /nfts/ownership/tokens/{id}/status | Update token ownership status

# **UpdateTokenOwnershipStatus**
> UpdateTokenOwnershipStatus(ctx, id, optional)
Update token ownership status

Updates token status for a tenant, in all tenant vaults. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **id** | **string**| (Required) NFT ID | 
 **optional** | ***Status12ApiUpdateTokenOwnershipStatusOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Status12ApiUpdateTokenOwnershipStatusOpts struct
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


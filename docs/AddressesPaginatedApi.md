# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetAddressesPaginated**](AddressesPaginatedApi.md#GetAddressesPaginated) | **Get** /vault/accounts/{vaultAccountId}/{assetId}/addresses_paginated | Get addresses (Paginated)

# **GetAddressesPaginated**
> InlineResponse2004 GetAddressesPaginated(ctx, vaultAccountId, assetId, optional)
Get addresses (Paginated)

Returns a paginated response of the addresses for a given vault account and asset. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor, Viewer.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **vaultAccountId** | **string**| (Required) The ID of the vault account to return | 
  **assetId** | **string**| (Required) The ID of the asset | 
 **optional** | ***AddressesPaginatedApiGetAddressesPaginatedOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AddressesPaginatedApiGetAddressesPaginatedOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **limit** | **optional.String**|  | 
 **before** | **optional.String**|  | 
 **after** | **optional.String**|  | 

### Return type

[**InlineResponse2004**](inline_response_200_4.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


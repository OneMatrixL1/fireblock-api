# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetRegisteredDevicesPaginated**](DevicesPaginatedApi.md#GetRegisteredDevicesPaginated) | **Get** /ncw/wallets/{walletId}/devices_paginated | Get registered devices - paginated

# **GetRegisteredDevicesPaginated**
> InlineResponse20025 GetRegisteredDevicesPaginated(ctx, walletId, optional)
Get registered devices - paginated

Get a paginated list of registered devices for a specific Non Custodial Wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 
 **optional** | ***DevicesPaginatedApiGetRegisteredDevicesPaginatedOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a DevicesPaginatedApiGetRegisteredDevicesPaginatedOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **sort** | **optional.String**| Sort by fields | 
 **pageCursor** | **optional.String**| Cursor to the next page | 
 **pageSize** | **optional.String**| Amount of results to return in the next page | 
 **order** | **optional.String**| Is the order ascending or descending | 

### Return type

[**InlineResponse20025**](inline_response_200_25.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetDeviceKeySetupState**](DeviceIdApi.md#GetDeviceKeySetupState) | **Get** /ncw/wallets/{walletId}/devices/{deviceId}/setup_status | Get device key setup state
[**GetEmbeddedWalletDevice**](DeviceIdApi.md#GetEmbeddedWalletDevice) | **Get** /ncw/wallets/{walletId}/devices/{deviceId} | Get Embedded Wallet Device
[**UpdateDeviceStatus**](DeviceIdApi.md#UpdateDeviceStatus) | **Patch** /ncw/wallets/{walletId}/devices/{deviceId}/status | Update device status

# **GetDeviceKeySetupState**
> InlineResponse20023 GetDeviceKeySetupState(ctx, walletId, deviceId)
Get device key setup state

Get the state of the specific device setup key under a specific Non Custodial Wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 
  **deviceId** | **string**| (Required) Device Id | 

### Return type

[**InlineResponse20023**](inline_response_200_23.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetEmbeddedWalletDevice**
> InlineResponse20024 GetEmbeddedWalletDevice(ctx, walletId, deviceId)
Get Embedded Wallet Device

Get specific device for a specific s Wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 
  **deviceId** | **string**| (Required) Device Id | 

### Return type

[**InlineResponse20024**](inline_response_200_24.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **UpdateDeviceStatus**
> UpdateDeviceStatus(ctx, walletId, deviceId, optional)
Update device status

Update the enabled/disabled status of a specific device for a Non Custodial Wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 
  **deviceId** | **string**| (Required) Device Id | 
 **optional** | ***DeviceIdApiUpdateDeviceStatusOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a DeviceIdApiUpdateDeviceStatusOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **body** | [**optional.Interface of DeviceIdStatusBody**](DeviceIdStatusBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


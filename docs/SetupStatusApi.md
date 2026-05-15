# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetDeviceKeySetupState**](SetupStatusApi.md#GetDeviceKeySetupState) | **Get** /ncw/wallets/{walletId}/devices/{deviceId}/setup_status | Get device key setup state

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


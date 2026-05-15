# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetWalletKeySetupState**](SetupStatus1Api.md#GetWalletKeySetupState) | **Get** /ncw/wallets/{walletId}/setup_status | Get wallet key setup state

# **GetWalletKeySetupState**
> InlineResponse20026 GetWalletKeySetupState(ctx, walletId)
Get wallet key setup state

Get the key setup state for a specific Non Custodial Wallet, including required algorithms and device setup status

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 

### Return type

[**InlineResponse20026**](inline_response_200_26.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

